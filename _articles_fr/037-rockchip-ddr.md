---
title: 'Guide du développeur Rockchip DDR : fréquence, capacité, validation, diagrammes oculaires et ECC'
description: Référence technique complète Rockchip DDR V2.7.2 couvrant le développement, le dépannage, la validation de la mémoire, les analyses oculaires, la bande passante, l'inspection des soudures et HAL ECC.
translation_key: 037-rockchip-ddr
slug: 037-rockchip-ddr
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- DDR
- ECC
- RK3588
- RK3576
- Rockchip
keywords: ArmSoM Rockchip DDR LPDDR4 LPDDR5 ECC RK3588 RK3576
excerpt: Référence technique complète Rockchip DDR V2.7.2 couvrant le développement, le dépannage, la validation de la mémoire, les analyses oculaires, la bande passante, l'inspection des soudures et HAL ECC.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur Rockchip DDR : fréquence, capacité, validation, diagrammes oculaires et ECC

Il s'agit d'une référence de plate-forme de Rockchip DDR V2.7.2, et non d'un rapport de test ArmSoM ou d'une garantie que chaque carte prend en charge toutes les fonctionnalités. La source couvre plusieurs générations de SoC, les noyaux Linux 3.0/3.10/4.4 et versions ultérieures, Android, U-Boot, chargeur, Trust/ATF et HAL. Vérifiez la carte exacte, le périphérique DRAM et le routage, le SoC, la branche SDK/BSP, le bac DDR, la combinaison Trust et noyau. L'adaptation spécifique à la carte ArmSoM n'a pas été validée sur le matériel.

L'article chinois suit le PDF chinois de 110 pages ; l'article en anglais suit le PDF anglais de 115 pages et le russe traduit le texte anglais complet. Les deux sont V2.7.2. L'anglais inclut en outre le §6.2.1 pour la configuration de l'interface de l'outil en anglais, en décalant les numéros de section suivants dans le chapitre 6. Les calculs de capacité, les marqueurs oculaires, les déclarations de version et les chemins présentent également des divergences de source ; ceux-ci sont conservés explicitement en ligne et dans les [notes éditoriales](/docs/rockchip-ddr/EDITORIAL-NOTES.md), et non combinés silencieusement.

**Risque opérationnel :** la programmation du micrologiciel, les modifications de tension/fréquence/capacité, la suppression de RZQ, l'injection d'erreurs ECC et les tests de contrainte de mémoire peuvent endommager le matériel ou les données ou provoquer des réinitialisations. Les commandes source et les valeurs de débogage telles que 1.6V sont des exemples et non des recommandations pour les cartes ArmSoM arbitraires. Vérifiez les spécifications de la DRAM, les schémas, les limites électriques et le SDK correspondant ; sauvegarder les données et utiliser du matériel de test contrôlé. Aucune commande matérielle n'a été exécutée. Toutes les observations et mesures rapportées sont des exemples de sources. Les chemins d'outils/ressources référencés n'impliquent pas que ces binaires sont distribués avec ce site Web.

Ressources officielles : [Documentation ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux), [rkbin](https://github.com/rockchip-linux/rkbin).

La préface source présente le développement de DDR SDRAM pour toutes les puces Rockchip. Son tableau de versions de produits indique « Tous les chipsets / Toutes les versions du noyau ». Ceci décrit la portée revendiquée par la source, et non la compatibilité vérifiée pour chaque combinaison.

| Jeu de puces | Version du noyau |
|---|---|
| Tout le chipset | Toutes les versions du noyau |

<!-- Source EN PDF p.7, block 0 -->

## 1. Chapitre 1 Guide du développeur de DDR-FAQ {#1-chapter-1-ddr-developer-guide-faq}

<!-- Source EN PDF p.7, block 1 -->

### 1.1 Quelle est la signification du journal DDR {#11-what-the-meaning-of-ddr-log}

<!-- Source EN PDF p.7, block 2 -->

Le journal DDR comprend le journal dans le chargeur et le journal dans le noyau. La log dans le chargeur est analysée comme suit :

<!-- Source EN PDF p.7, block 3 -->

```text
DDR Version 1.05 20170712//Version information of the DDR initialization code used to check
the version. From this line, you have entered the DDR initialization code.
In
SRX //If it prints SRX, means hot restart; without SRX, it means that it is cold boot. While
some chipset does not have this feature, there will not show SRX.
Channel a: DDR3 400MHz //The following log are the details of the DDR capacity. For more
explanation,please see the chapter"How to Check the Capacity of DDR".
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Channel b: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Memory OK //This is the result of DDR self-test, the first "Memroy OK" is the self-test
result of Channel a.
Memory OK //It is the self-test result of Channel b.If Channel a or b shows an error,
turning out that something wrong with the welding; no error, indicating that the current
self-test is good.But whether the entire DDR can work stably or not,also depends on the
subsequent stages of operation results.
OUT //After this line, the DDR initialization code is exited.
```

<!-- Source EN PDF p.7, block 4 -->

Vous trouverez ci-dessous le journal DDR des noyaux 3.0 et 3.10 :

<!-- Source EN PDF p.7, block 5 -->

```text
[ 0.528564] DDR DEBUG: version 1.00 20150126 //Version information
[ 0.528690] DDR DEBUG: Channel a: //The details of the DDR capacity
[ 0.528701] DDR DEBUG: DDR3 Device
[ 0.528716] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528727] DDR DEBUG: Channel b:
[ 0.528736] DDR DEBUG: DDR3 Device
[ 0.528750] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
//The following information about DDR specialize for DDR engineer debug, please ignore it.
//After "DDR DEBUG" print end, which means DDR initialization finishes in kernel.
```

<!-- Source EN PDF p.7, block 6 -->

Le noyau 3.10 aura également le journal suivant, qui correspond aux informations de sortie du module de mise à l'échelle de fréquence DDR.

<!-- Source EN PDF p.8, block 7 -->

```text
[ 1.473637] ddrfreq: verion 1.2 20140526 //DDR frequency scaling module version
[ 1.473653] ddrfreq: normal 396MHz video_1080p 240MHz video_4k 396MHz dualview 396MHz
idle 0MHz suspend 200MHz reboot 396MHz //The frequencies which read from dts table are
corresponding to the different scenarios.
[ 1.473661] ddrfreq: auto-freq=1 //This line reflects load scaling functon is enable or
not,"1" means on,"0" means off.
[ 1.473667] ddrfreq: auto-freq-table[0] 240MHz //the table of the load scaling
[ 1.473673] ddrfreq: auto-freq-table[1] 324MHz
[ 1.473678] ddrfreq: auto-freq-table[2] 396MHz
[ 1.473683] ddrfreq: auto-freq-table[3] 528MHz
//If crash or block in this print porcedure,it is most likely DDR frequency scaling bug.
```

<!-- Source EN PDF p.8, block 8 -->

Dans les versions postérieures au noyau 3.10, les informations sur la capacité DDR ne sont plus imprimées dans le noyau.

<!-- Source EN PDF p.8, block 9 -->

### 1.2 Comment intégrer Rockchip DDR Bin dans un chargeur terminé et utilisable {#12-how-to-integrate-rockchip-ddr-bin-into-a-completed-and-usable-loader}

<!-- Source EN PDF p.8, block 10 -->

1\. Mettez le bin DDR dans le répertoire correspondant du rk\rkbin\bin\ du projet U-Boot.

<!-- Source EN PDF p.8, block 11 -->

2\. Supprimez le fichier bin DDR d'origine.

<!-- Source EN PDF p.8, block 12 -->

3\. Renommez le nouveau bac DDR avec le nom qui a été supprimé.

<!-- Source EN PDF p.8, block 13 -->

4\. Compilez U-Boot (voir "Rockchip-Developer-Guide-UBoot-nextdev.pdf"), il générera le fichier de chargement correspondant.

<!-- Source EN PDF p.8, block 14 -->

5\. Confirmez que le chargeur a déjà été mis à jour correctement selon le journal du chargeur.

<!-- Source EN PDF p.8, block 15 -->

Résumez le répertoire correspondant de toutes les plates-formes DDR bin comme ci-dessous :

<!-- Source EN PDF p.9, block 16 -->

| Type de puce | Chemin | Remarque |
|---|---|---|
| PX30 | rk\rkbin\bin\rk33\px30_ddr_333MHz_vX.XX.bin |  |
| PX3SE | rk\rkbin\bin\rk31\px3se_ddr_300MHz_vX.XX_uartX.bin |  |
| RK1808 | rk\rkbin\bin\rk1x\rk1808_ddr_XXXMHz_vX.XX.bin |  |
| RK3036 | rk\rkbin\bin\rk30\rk3036_ddr_XXXMHz_vX.XX.bin | 1 |
| RK3126 RK3126B RK3126C | rk\rkbin\bin\rk31\rk3126_ddr3_300MHz_vX.XX.bin |  |
| RK3128 | rk\rkbin\bin\rk31\rk3128_ddr_300MHz_vX.XX.bin |  |
| RK3288 | rk\rkbin\bin\rk32\rk3288_ddr_400MHz_vX.XX.bin |  |
| RK322x | rk\rkbin\bin\rk32\rk322x_ddr_XXXMHz_vX.XX.bin |  |
| RK322xh | rk\rkbin\bin\rk33\rk322xh_ddr_333MHz_vX.XX.bin |  |
| RK3308 | rk\rkbin\bin\rk33\rk3308_ddr_XXXMHz_uartX_mX_vX.XX.bin |  |
| RK3326 | rk\rkbin\bin\rk33\rk3326_ddr_333MHz_vX.XX.bin |  |
| RK3328 | rk\rkbin\bin\rk33\rk3328_ddr_XXXMHz_vX.XX.bin |  |
| RK3368 | rk\rkbin\bin\rk33\rk3368_ddr_600MHz_vX.XX.bin |  |
| RK3399 | rk\rkbin\bin\rk33\rk3399_ddr_XXXMHz_vX.XX.bin | 2 |
| RK3399PRO | rk\rkbin\bin\rk33\rk3399pro_ddr_XXXMHz_vX.XX.bin |  |
| RK3528 | rk\rkbin\bin\rk35\rk3528_ddr_XXXMHz_vX.XX.bin | 3 |
| RK3562 | rk\rkbin\bin\rk35\rk3562_ddr_XXXMHz_vX.XX.bin |  |
| RK3566 | rk\rkbin\bin\rk35\rk3566_ddr_XXXMHz_vX.XX.bin |  |
| RK3568 | rk\rkbin\bin\rk35\rk3568_ddr_XXXMHz_vX.XX.bin |  |
| RK3576 | rk\rkbin\bin\rk35\rk3576_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin |  |
| RK3588 | rk\rkbin\bin\rk35\rk3588_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin |  |
| RV1106 | rk\rkbin\bin\rv11\rv1106_ddr_XXXMHz_vX.XX.bin |  |
| RV1108 | rk\rkbin\bin\rv11\rv1108_ddr_vX.XX.bin |  |
| RV1126 | rk\rkbin\bin\rv11\rv1126_ddr_XXXMHz_vX.XX.bin |  |
| Future nouvelle plate-forme | Ils sont tous placés dans le répertoire rk\rkbin\bin selon une convention de nommage similaire, et peuvent être recherchés par eux-mêmes |  |

<!-- Source EN PDF p.9, block 17 -->

Note 1: Pour utiliser la fréquence spécifiée dans rk\rkbin\RKBOOT\RK3036_ECHOMINIALL.ini ou RK3036MINIALL.ini . Et RK3036_ECHOMINIALL.ini est spécial pour les produits ECHO, les autres produits RK3036 utilisent RK3036MINIALL.ini. Pour savoir comment vérifier la machine ECHO, veuillez consulter le département produit du système Rockchip.

<!-- Source EN PDF p.9, block 18 -->

Note 2: Pour utiliser la fréquence spécifiée dans le fichier rk\rkbin\RKBOOT\RK3399MINIALL.ini.

<!-- Source EN PDF p.9, block 19 -->

Note 3: Conception matérielle RK3528 pour PCB non-couches-2, DDR non-4BIT. Pour PCB 2 couches ou DDR 4BIT, veuillez consulter les instructions spéciales pour le bac de DDR ci-dessous.

<!-- Source EN PDF p.10, block 20 -->

Remarque 4 : Les nouvelles plates-formes sont placées dans le répertoire rk\rkbin\bin\ selon des règles de dénomination similaires et peuvent être recherchées par vous-même.

<!-- Source EN PDF p.10, block 21 -->

### 1.3 Plateforme avec bac DDR 4 points de fréquence {#13-platform-with-4-frequency-points-ddr-bin}

<!-- Source EN PDF p.10, block 22 -->

Les fichiers bin DDR des plateformes suivantes contiennent tous 4 fréquences DDR. Le point de fréquence le plus élevé est reflété dans le nom du bac DDR, tel que rv1126_ddr_924MHz_v1.05.bin , et le dernier point de fréquence est 924M.

<!-- Source EN PDF p.10, block 23 -->

Seules ces 4 fréquences peuvent être utilisées dans le noyau. Si vous souhaitez modifier 4 fréquences, voir le chapitre "Modifier le fichier bin DDR".

<!-- Source EN PDF p.10, block 24 -->

Généralement, les 4 fréquences par défaut sont les suivantes :

<!-- Source EN PDF p.10, block 25 -->

| Plateforme | Fichier | Contient la fréquence (MHz) |
|---|---|---|
| RK3528 | rk3528_ddr_XXXMHz_vX.XX.bin | 324 528 780 et la fréquence dans le nom du fichier |
| RK3562 | rk3562_ddr_XXXMHz_vX.XX.bin | 324 528 780 et la fréquence dans le nom du fichier |
| RK3566 | rk3566_ddr_XXXMHz_vX.XX.bin | 324 528 780 et la fréquence dans le nom du fichier |
| RK3568 | rk3568_ddr_XXXMHz_vX.XX.bin | 324 528 780 et la fréquence dans le nom du fichier |
| RK3576 | rk3576_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin | LP4/LP4X:528,1068,1560, et la fréquence dans le nom de fichier LP5/LP5X:534,1320,1968, et la fréquence dans le nom de fichier |
| RK3588 | rk3588_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin | LP4/LP4X:528,1068,1560, et la fréquence dans le nom de fichier LP5/LP5X:534,1320,1968, et la fréquence dans le nom de fichier |
| RV1126 | rv1126_ddr_XXXMHz_vX.XX.bin | 328 528 784 et la fréquence dans le nom du fichier |

<!-- Source EN PDF p.10, block 26 -->

Ces 4 points de fréquence peuvent être visualisés à partir du journal du port série du chargeur, comme suit :

<!-- Source EN PDF p.10, block 27 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies */
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.10, block 28 -->

Vous pouvez également utiliser le rkbin/tools/ddrbin_tool pour lire les quatre fréquences actuelles, comme

<!-- Source EN PDF p.10, block 29 -->

```text
./ddrbin_tool px30 -g gen_param.txt px30_ddr_333MHz_v1.15.bin
```

<!-- Source EN PDF p.10, block 30 -->

Pour plus d'informations sur ddrbin_tool, consultez les instructions détaillées.

<!-- Source EN PDF p.11, block 31 -->

### 1.4 Instructions spéciales pour le bac DDR {#14-special-instructions-for-ddr-bin}

<!-- Source EN PDF p.11, block 32 -->

Pour les fichiers bin DDR sous rk\rkbin\bin, certaines particularités doivent être expliquées.

<!-- Source EN PDF p.11, block 33 -->

RK3399

<!-- Source EN PDF p.11, block 34 -->

Comme différents types de DDR de RK3399 prennent en charge différentes fréquences, et que le nom du bac DDR ne spécifie pas la fréquence par type, cela crée de la confusion pour certains clients.

<!-- Source EN PDF p.11, block 35 -->

| Fichier | DDR3/LP3: chargeuse de sortie de fréquence (MHz) | DDR3/LP3: fréquences du noyau (MHz) | LP4: chargeuse de sortie de fréquence (MHz) | LP4: fréquences du noyau (MHz) |
|---|---|---|---|---|
| rk33\rk3399_ddr_666MHz_v1.30.bin | 666 | <=666 | 416 | 328, 416, 666, 856 |
| rk33\rk3399_ddr_800MHz_v1.30.bin | 800 | <=800 | 856 | 328,416, 666, 856 |
| rk33\rk3399_ddr_933MHz_v1.30.bin | 933 | <=933 | 856 | 328, 416, 666, 856, 933 |

<!-- Source EN PDF p.11, block 36 -->

poubelle avec le suffixe "eyescan"

<!-- Source EN PDF p.11, block 37 -->

Le bac DDR suffixé par eyecan est utilisé pour synthétiser un chargeur capable d'obtenir le diagramme oculaire 2D du signal DDR, tel que

<!-- Source EN PDF p.11, block 38 -->

```text
rk\rkbin\bin\rk35\rk3566_ddr_1056MHz_eyescan_v1.16.bin
```

<!-- Source EN PDF p.11, block 39 -->

```text
rk\rkbin\bin\rk35\rk3588_ddr_lp4_2112MHz_lp5_2736MHz_eyescan_v1.11.bin
```

<!-- Source EN PDF p.11, block 40 -->

```text
rk\rkbin\bin\rk35\rk3562_ddr_1332MHz_eyescan_v1.04.bin
```

<!-- Source EN PDF p.11, block 41 -->

```text
rk\rkbin\bin\rk35\rk3568_ddr_1560MHz_eyescan_v1.16.bin
```

<!-- Source EN PDF p.11, block 42 -->

poubelle avec le suffixe "ultra"

<!-- Source EN PDF p.11, block 43 -->

consommation ultra faible pour les livres électroniques, utilisée avec du matériel de livre électronique, tel que

<!-- Source EN PDF p.11, block 44 -->

```text
rk\rkbin\bin\rk35\rk3566_ddr_XXXMHz_ultra_v1.10.bin
```

<!-- Source EN PDF p.11, block 45 -->

```text
rk\rkbin\bin\rk35\rk3562_ddr_XXXMHz_ultra_v1.05.bin
```

<!-- Source EN PDF p.11, block 46 -->

bin avec le suffixe "tb"

<!-- Source EN PDF p.11, block 47 -->

Il est utilisé pour la mise en marche rapide. Lors de l'utilisation, vous devez sélectionner la boîte correspondant au type de DDR, comme

<!-- Source EN PDF p.11, block 48 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_ddr4_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 49 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_ddr3_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 50 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_lp3_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 51 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_lp4_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 52 -->

Utilisé pour le démarrage rapide RV1106, utilisé pour DDR3

<!-- Source EN PDF p.11, block 53 -->

```text
rk\rkbin\bin\rv11\rv1106_ddr_924MHz_tb_v1.13.bin
```

<!-- Source EN PDF p.12, block 54 -->

3528 avec "PCB"

<!-- Source EN PDF p.12, block 55 -->

Pour la conception DDR 4BIT

<!-- Source EN PDF p.12, block 56 -->

```text
rk\rkbin\bin\rk35\rk3528_ddr_1056MHz_4BIT_PCB_v1.07.bin
```

<!-- Source EN PDF p.12, block 57 -->

Pour la conception de PCB à 2 couches

<!-- Source EN PDF p.12, block 58 -->

```text
rk\rkbin\bin\rk35\rk3528_ddr_1056MHz_2L_PCB_v1.07.bin
```

<!-- Source EN PDF p.12, block 59 -->

### 1.5 Modifier le fichier bin DDR {#15-modify-the-ddr-bin-file}

<!-- Source EN PDF p.12, block 60 -->

Le fichier bin DDR mentionné dans le chapitre ci-dessus est utilisé pour initialiser le DDR lors du démarrage. Grâce aux outils fournis par Rockchip, vous pouvez modifier le fichier bin DDR pour modifier les paramètres d'initialisation DDR, la fréquence DDR, fermer le port série, modifier la vitesse de transmission du port série, etc.

<!-- Source EN PDF p.12, block 61 -->

rk_ddrBin_tool_windows

<!-- Source EN PDF p.12, block 62 -->

Il est recommandé d'utiliser rk_ddrBin_tool_windows, un outil avec une interface utilisateur et facile à utiliser.

<!-- Source EN PDF p.12, block 63 -->

Les outils sont disponibles à l'adresse suivante :

<!-- Source EN PDF p.12, block 64 -->

```text
https://redmine.rock-chips.com/documents/49 -> rk_ddrBin_tool_windows_Vx.xx.7z
```

<!-- Source EN PDF p.12, block 65 -->

Généralement, il existe plusieurs packages compressés et vous devez tous les télécharger puis les décompresser.

<!-- Source EN PDF p.12, block 66 -->

Sous l'aide de l'outil, vous trouverez un guide d'utilisation.

<!-- Source EN PDF p.12, block 67 -->

```text
rkbin/tools/ddrbin_tool
```

<!-- Source EN PDF p.12, block 68 -->

Cet outil est en mode ligne de commande. Dans le cadre du projet rkbin, rkbin/tools/ddrbin_tool

<!-- Source EN PDF p.12, block 69 -->

La documentation est rkbin/tools/ddrbin_tool_user_guide.txt

<!-- Source EN PDF p.12, block 70 -->

Modifications fréquemment vues :

<!-- Source EN PDF p.12, block 71 -->

Changer la fréquence DDR

<!-- Source EN PDF p.12, block 72 -->

Pour les SOC ne supportant que 4 fréquences DDR, voir le chapitre « Plateforme avec bin DDR 4 points de fréquence ».

<!-- Source EN PDF p.12, block 73 -->

Vous pouvez modifier les 4 fréquences correspondantes selon le type de DDR. Par exemple, ci-dessous montre les quatre fréquences de LPDDR4

<!-- Source EN PDF p.12, block 74 -->

![Chiffre technique source — PDF 12](/docs/rockchip-ddr/assets/en-p12-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| lp4_freq | 2112 | 300-2133 | MHz | Fréquence initiale du DDR (FSP_0) |
| lp4_f1_freq_mhz | 528 | 300-2133 | MHz | Fréquence DDR FSP_1 pour la mise à l'échelle |
| lp4_f2_freq_mhz | 1068 | 300-2133 | MHz | Fréquence DDR FSP_2 pour la mise à l'échelle |
| lp4_f3_freq_mhz | 1560 | 300-2133 | MHz | Fréquence DDR FSP_3 pour la mise à l'échelle |

<!-- Source EN PDF p.12, block 75 -->

Changer le port série

<!-- Source EN PDF p.12, block 76 -->

![Chiffre technique source — PDF 12](/docs/rockchip-ddr/assets/en-p12-figure2.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| identifiant uart | 0 |  | — | ID UART ; 0xf désactive la sortie UART |

<!-- Source EN PDF p.12, block 77 -->

Changer le débit en bauds du port série

<!-- Source EN PDF p.13, block 78 -->

![Chiffre technique source — PDF 13](/docs/rockchip-ddr/assets/en-p13-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| identifiant uart | 0 |  | — | ID UART ; 0xf désactive la sortie UART |
| uart iomux | 0 |  | — | UART IOMUX |
| débit en bauds uart | 1500000 |  | bps | Prend en charge 115200 ou 1500000 |

<!-- Source EN PDF p.13, block 79 -->

### 1.6 Comment changer la fréquence DDR dans U-Boot {#16-how-to-change-ddr-frequency-in-u-boot}

<!-- Source EN PDF p.13, block 80 -->

RK322x

<!-- Source EN PDF p.13, block 81 -->

La méthode de modification suivante est supportée uniquement par RK322x. La méthode est de modifier arch/arm/boot/dts/rk322x.dtsi dans le code noyau-3.10.

<!-- Source EN PDF p.13, block 82 -->

```text
dram: dram {
    compatible = "rockchip,rk322x-dram";
    status = "okay";
    dram_freq = <786000000>;
    rockchip,dram_timing = <&dram_timing>;
};
```

<!-- Source EN PDF p.13, block 83 -->

Vous devez simplement modifier "dram_freq" dans le bloc de code et l'unité ci-dessus est ici Hz. La fréquence peut être sélectionnée librement.

<!-- Source EN PDF p.13, block 84 -->

U-Boot analysera automatiquement ce DTS, puis le lira et le mettra à l'échelle à la fréquence correspondante.

<!-- Source EN PDF p.13, block 85 -->

RK3576/RK3588

<!-- Source EN PDF p.13, block 86 -->

La méthode de modification suivante est uniquement supportée par RK3576 et RK3588. Lorsque le chargeur initialise DDR, ces plateformes initialisent 4 fréquences DDR pour une utilisation ultérieure du noyau, et sortent du chargeur à la fréquence la plus élevée par défaut et poursuivent les procédures suivantes.

<!-- Source EN PDF p.13, block 87 -->

Les F1, F2, F3 et F0 suivants sont ces quatre fréquences. La valeur par défaut est de quitter avec F0.

<!-- Source EN PDF p.13, block 88 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies */
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.13, block 89 -->

Lorsque vous devez modifier la fréquence DDR sous U-Boot, il vous suffit de modifier la fréquence de sortie du chargeur.

<!-- Source EN PDF p.14, block 90 -->

Grâce à l'outil décrit dans "Modifier le fichier de bin DDR", trouvez le paramètre boot_fsp et vous pouvez choisir la fréquence de F0/F1/F2/F3 utilisée comme fréquence pour quitter le chargeur. De cette façon, la fréquence de DDR en U-Boot peut être modifiée.

<!-- Source EN PDF p.14, block 91 -->

![Chiffre technique source — PDF 14](/docs/rockchip-ddr/assets/en-p14-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| boot_fsp | 0 |  | — | Fréquence DDR entrant dans le système après initialisation : 0=fsp0, 1=fsp1, 2=fsp2, 3=fsp3 |

<!-- Source EN PDF p.14, block 92 -->

### 1.7 Comment activer/désactiver la fonction de mise à l'échelle de fréquence DDR dans le noyau {#17-how-to-enabledisable-the-ddr-frequency-scaling-function-in-the-kernel}

<!-- Source EN PDF p.14, block 93 -->

Tout d'abord, confirmez que la puce supporte l'échelle de fréquence DDR dans le noyau. Après cela, vous pouvez activer ou désactiver la fonction de mise à l'échelle de fréquence comme méthode suivante:

<!-- Source EN PDF p.14, block 94 -->

Pour le noyau 4.4 et les versions ultérieures, vous devez trouver le nœud dmc final dans dts. Changez le statut en "désactivé" pour désactiver la fonction de mise à l'échelle DDR dans le noyau. À l’inverse, passer à « ok » permettra la mise à l’échelle de la fréquence DDR.

<!-- Source EN PDF p.14, block 95 -->

Note 1: Pour RK3576 et RK3588, après avoir activé la fonction de mise à l'échelle DDR par le nœud dmc dts, vérifiez si l'attribut "centre-approvisionnement" et "mem-approvisionnement" sous le noeud dmc est correctement configuré en fonction de la connexion électrique utilisée par le matériel produit. Les valeurs de configuration de ces attributs représentent le nom des nœuds régulateurs qui fournissent de la puissance au module DDR sur le

<!-- Source EN PDF p.14, block 96 -->

Côté SOC ainsi qu'au LOGIC.

<!-- Source EN PDF p.14, block 97 -->

La valeur par défaut pour RK3576 est la fourniture centrale = `<&vdd_ddr_s0>` , la fourniture de mem = `<&vdd_logic_s0>` .

<!-- Source EN PDF p.14, block 98 -->

La valeur par défaut pour RK3588 est la fourniture centrale = `<&vdd_ddr_s0>` , la fourniture de mem = `<&vdd_log_s0>` .

<!-- Source EN PDF p.14, block 99 -->

Si le nœud dmc ne dispose pas de cet attribut, le pilote dmc ne pourra pas se charger. Le journal du noyau est le suivant.

<!-- Source EN PDF p.14, block 100 -->

```text
rockchip-dmc dmc: Cannot get the regulator "center"
```

<!-- Source EN PDF p.14, block 101 -->

Remarque 2 : Pour les autres plates-formes, après avoir activé la fonction de mise à l'échelle DDR via le nœud dts dmc, vérifiez si l'attribut « center-supply » sous le nœud dmc est correctement configuré en fonction de la connexion d'alimentation utilisée par le matériel réel du produit. La valeur de configuration de cet attribut représente le nom du nœud régulateur qui alimente le module DDR côté SOC.

<!-- Source EN PDF p.14, block 102 -->

La valeur par défaut pour RK3399 est la fourniture centrale = `<&vdd_center>` ;

<!-- Source EN PDF p.14, block 103 -->

et la valeur par défaut pour d'autres plateformes telles que PX30/RK3568/RV1126 est la fourniture centrale=`<&vdd_logic>` .

<!-- Source EN PDF p.14, block 104 -->

Si le nœud dmc ne dispose pas de cet attribut, le pilote dmc ne pourra pas se charger. Le journal du noyau est le suivant.

<!-- Source EN PDF p.14, block 105 -->

```text
rockchip-dmc dmc: Cannot get the regulator "center"
```

<!-- Source EN PDF p.14, block 106 -->

Remarque 3 : Il est préférable de conserver le statut du nœud dfi cohérent avec le nœud dmc, car le nœud dmc restreint par le nœud dfi dans le code de latence, le nœud dfi "désactivé" rendrait le nœud dmc invalide.

<!-- Source EN PDF p.14, block 107 -->

Par exemple, RK3399 EVB, le nœud final dmc est en arch/arm64/boot/dts/rockchip/rk3399-evb.dtsi .

<!-- Source EN PDF p.15, block 108 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    center-supply = <&vdd_center>; /* This requires the customer to configure it according
to the actual hardware circuit*/
    status = "okay"; /* enable kernel DDR scaling function */
    ...
};
```

<!-- Source EN PDF p.15, block 109 -->

```text
&dfi {
    status = "disabled";
};
&dmc {
    status = "disabled"; /* disable kernel DDR scaling function */
    ...
};
```

<!-- Source EN PDF p.15, block 110 -->

Pour le noyau 3.10, vous devez trouver le nœud clk_ddr_dvfs_table final dans dts. Modifier l'état pour "désactivé" pour désactiver la fonction de calibrage DDR dans le noyau. Inversement, modifier à "OK" va permettre la fonction de calibrage DDR.

<!-- Source EN PDF p.15, block 111 -->

Par exemple, la clk_ddr_dvfs_table finale de la carte SDK RK3288 est en arch/arm/boot/dts/rk3288-tb_8846.dts.

<!-- Source EN PDF p.15, block 112 -->

```text
&clk_ddr_dvfs_table {
    ...
    status="okay"; /* enable kernel DDR scaling function */
};
```

<!-- Source EN PDF p.15, block 113 -->

```text
&clk_ddr_dvfs_table {
    ...
    status="disabled"; /* disable kernel DDR scaling function */
};
```

<!-- Source EN PDF p.15, block 114 -->

Pour le noyau 3.0, vous devez modifier dvfs_ddr_table dans le fichier borad-\*\*.c de niveau de carte, en laissant une seule fréquence DDR_FREQ_NORMAL dans la table, de sorte que DDR ne puisse pas changer de fréquence.

<!-- Source EN PDF p.15, block 115 -->

Par exemple, le fichier de carte du tableau SDK RK3066 est en arch/arm/mach-rk30/board-rk30-sdk.c comme ci-dessous :

<!-- Source EN PDF p.15, block 116 -->

```text
/* This table enable DDR scaling function */
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
/* This table disable DDR scaling function */
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    //{.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    //{.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.16, block 118 -->

### 1.8 Comment interdire l'inclusion de la mise à l'échelle DDR dans l'état d'initialisation {#18-how-to-prohibit-ddr-scaling-include-in-initialization-state}

<!-- Source EN PDF p.16, block 119 -->

Le sujet précédent vous parle simplement de la façon d'activer ou de désactiver la fonction de mise à l'échelle DDR, en vous laissant fonctionner sans mise à l'échelle.Mais il y a une exception dans l'initialisation, DDR va écaller la fréquence une fois dans ddr_init lorsque vous activez, pour mettre à jour le timing DDR pour des performances plus élevées.Ainsi, si vous avez besoin de désactiver la fonction de mise à l'échelle DDR inclus dans ddr_init , vous devez modifier le code mentionné au chapitre "Comment activer/désactiver la fonction de mise à l'échelle DDR dans le noyau" et le code ci-dessous:

<!-- Source EN PDF p.16, block 120 -->

Pour le noyau 4.4 et versions ultérieures

<!-- Source EN PDF p.16, block 121 -->

Seulement après le chapitre « Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau », la calibration de fréquence DDR cessera de fonctionner, inclus dans ddr_init .

<!-- Source EN PDF p.16, block 122 -->

Pour le noyau 3.10

<!-- Source EN PDF p.16, block 123 -->

Type de puce : RK322X

<!-- Source EN PDF p.16, block 124 -->

Emplacement du code : AUCUN code dans le noyau

<!-- Source EN PDF p.16, block 125 -->

Méthode : modifier le nœud Dram sur "désactivé" uniquement

<!-- Source EN PDF p.16, block 126 -->

```text
dram: dram {
    compatible = "rockchip,rk322x-dram";
    status = "disabled"; /* Please,modify here! */
    dram_freq = <786000000>;
    rockchip,dram_timing = <&dram_timing>;
};
```

<!-- Source EN PDF p.16, block 127 -->

Type de puce : RK3188

<!-- Source EN PDF p.16, block 128 -->

Emplacement du code: fonction ddr_init() dans le fichier arch/arm/mach-rockchip/ddr_rk30.c

<!-- Source EN PDF p.16, block 129 -->

Type de puce : RK3288

<!-- Source EN PDF p.16, block 130 -->

Emplacement du code: fonction ddr_init() dans le fichier arch/arm/mach-rockchip/ddr_rk32.c

<!-- Source EN PDF p.16, block 131 -->

Type de puce : RK3126B, RK3126C qui firmware sans trust.img

<!-- Source EN PDF p.16, block 132 -->

Emplacement du code: fonction ddr_init() dans le fichier arch/arm/mach-rockchip/ddr_rk3126b.c

<!-- Source EN PDF p.16, block 133 -->

Type de puce : RK3126/RK3128

<!-- Source EN PDF p.16, block 134 -->

Emplacement du code: fonction ddr_init() dans le fichier ./arch/arm/mach-rockchip/ddr_rk3126.c

<!-- Source EN PDF p.16, block 135 -->

Méthode : commenter les lignes suivantes dans le code de fonction ddr_init() :

<!-- Source EN PDF p.17, block 136 -->

```text
if(freq != 0)
    value = clk_set_rate(clk, 1000*1000*freq);
else
    value = clk_set_rate(clk, clk_get_rate(clk));
```

<!-- Source EN PDF p.17, block 137 -->

Type de puce : RV1108

<!-- Source EN PDF p.17, block 138 -->

Emplacement du code: fonction ddr_init() dans le fichier arch/arm/mach-rockchip/ddr_rv1108.c

<!-- Source EN PDF p.17, block 139 -->

Méthode : commenter les lignes suivantes dans le code de fonction ddr_init() :

<!-- Source EN PDF p.17, block 140 -->

```text
if (freq == 0)
_ddr_change_freq(ddr_freq_current);
else
_ddr_change_freq(freq);
```

<!-- Source EN PDF p.17, block 141 -->

L'autre puce, incluant RK3126B et RK3126C qui firmware avec trust.img, n'a besoin de faire que suivre le chapitre "Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau", l'échelle de fréquence DDR cessera de fonctionner, inclus dans ddr_init . Pour le noyau 3.0

<!-- Source EN PDF p.17, block 142 -->

```text
Code Path
```

<!-- Source EN PDF p.17, block 143 -->

| Type de puce | Chemin du code |
|---|---|
| RK3066 | Fonction arch/arm/mach-rk30/ddr.c, ddr_init() |
| RK3026, RK3028A | Fonction arch/arm/mach-rk2928/ddr.c, ddr_init() |

<!-- Source EN PDF p.17, block 144 -->

```text
arch/arm/mach-rk2928/ddr.c, ddr_init() function
```

<!-- Source EN PDF p.17, block 145 -->

Méthode : commenter les lignes suivantes dans le code de fonction ddr_init()

<!-- Source EN PDF p.17, block 146 -->

```text
if(freq != 0)
    value=ddr_change_freq(freq);
else
    value=ddr_change_freq(clk_get_rate(clk_get(NULL, "ddr"))/1000000);
```

<!-- Source EN PDF p.17, block 147 -->

### 1.9 Comment vérifier la capacité DDR {#19-how-to-check-the-ddr-capacity}

<!-- Source EN PDF p.17, block 148 -->

Si vous recherchez approximativement une capacité DDR, utilisez la commande suivante pour vérifier la capacité MemTotal. Cette capacité semble un peu plus petite que la réalité, veuillez l'estimer à une valeur entière.

<!-- Source EN PDF p.17, block 149 -->

```text
root@rk3399:/ # cat /proc/meminfo
MemTotal: 3969804 kB
```

<!-- Source EN PDF p.17, block 150 -->

Si vous avez besoin de plus de détails sur la capacité DDR, suivez ceci :

<!-- Source EN PDF p.17, block 151 -->

Impression de la capacité DDR à 2 endroits, qui est en phase d'initialisation DDR dans le chargeur et le noyau. Il n'y a pas d'impression des informations sur la capacité DDR dans le noyau 4.4 et les versions ultérieures ; certaines puces ont des informations sur la capacité DDR dans le noyau 3.10 (voir le tableau ci-dessous). Les détails de la capacité DDR dans le chargeur sont disponibles sur toutes les puces. L'impression de la capacité DDR dans le chargeur doit être capturée par le port série, si vous utilisez ADB, vous manquerez cette partie.

<!-- Source EN PDF p.18, block 152 -->

| Type de puce | chargeur | noyau 3.0/3.10/ noyau 4.4 et versions ultérieures |
|---|---|---|
| RK3026 | √ | √ |
| RK3028A | √ | √ |
| RK3036 | √ | × |
| RK3066 | √ | √ |
| RK3126 | √ | √ |
| RK3126B, RK3126C avec trust.img | √ | × |
| RK3126B, RK3126C sans trust.img | √ | √ |
| RK3128 | √ | √ |
| RK3188 | √ | √ |
| RK322x | √ | × |
| RK322xh | √ | × |
| RK3288 | √ | √ |
| RK3328 | √ | × |
| RK3368 | √ | × |
| RK3399 | √ | × |
| RV1108 | √ | × |
| Autre SOC | √ | × |

<!-- Source EN PDF p.18, block 153 -->

√ signifie avoir une capacité d'impression

<!-- Source EN PDF p.18, block 154 -->

× signifie aucune capacité d'impression

<!-- Source EN PDF p.18, block 155 -->

Les informations DDR comprennent le type, la fréquence, le canal (a / b), la largeur du bus (BW), les lignes, les colonnes (col), les banques (BK), CS, la largeur du bus de la puce (die BW) et la capacité totale.

<!-- Source EN PDF p.18, block 156 -->

Avec un seul canal DDR dans le SoC, la capacité totale correspond à « Size » ou « Total capacity ». Avec deux canaux, elle correspond à la somme de ces valeurs pour les deux canaux.

<!-- Source EN PDF p.18, block 157 -->

Le détail de la capacité DDR dans le chargeur comme ci-dessous :

<!-- Source EN PDF p.19, block 158 -->

```text
DDR Version 1.05 20170712
In
Channel a: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Channel b: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Memory OK
Memory OK
OUT
```

<!-- Source EN PDF p.19, block 159 -->

Le détail de la capacité DDR dans le noyau comme ci-dessous :

<!-- Source EN PDF p.19, block 160 -->

```text
[ 0.528564] DDR DEBUG: version 1.00 20150126
[ 0.528690] DDR DEBUG: Channel a:
[ 0.528701] DDR DEBUG: DDR3 Device
[ 0.528716] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528727] DDR DEBUG: Channel b:
[ 0.528736] DDR DEBUG: DDR3 Device
[ 0.528750] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528762] DDR DEBUG: addr=0xd40000
```

<!-- Source EN PDF p.19, block 161 -->

### 1.10 Modifier la capacité DDR {#110-modify-ddr-capacity}

<!-- Source EN PDF p.19, block 162 -->

À l'heure actuelle, la capacité DDR de toutes les plates-formes Rockchip est automatiquement reconnue et ne nécessite pas que les clients configurent la capacité DDR. Des méthodes de modification de la capacité DDR sont fournies ici, principalement pour permettre aux clients d'évaluer les performances ou d'évaluer l'impact de la réduction de la capacité DDR.

<!-- Source EN PDF p.19, block 163 -->

Dans "Rockchip_Developer_Guide_UBoot_Nextdev_CN" -> "CH08 Debugging Methods" -> "Modifier la capacité de DDR", une autre méthode de modification est fournie.

<!-- Source EN PDF p.19, block 164 -->

Lors du démarrage, le code d'initialisation DDR transmettra la capacité DDR à U-Boot, et U-Boot supprimera une partie de la mémoire sécurisée puis la transmettra au noyau. Les utilisateurs peuvent modifier la capacité DDR transmise au noyau pendant la phase U-Boot.

<!-- Source EN PDF p.19, block 165 -->

Emplacement des codes :

<!-- Source EN PDF p.19, block 166 -->

```text
./arch/arm/mach-rockchip/param.c
```

<!-- Source EN PDF p.19, block 167 -->

Étapes de modification :

<!-- Source EN PDF p.19, block 168 -->

1\. Ajouter une impression pour afficher les informations actuelles sur la capacité de DDR

<!-- Source EN PDF p.19, block 169 -->

```text
struct memblock *param_parse_ddr_mem(int *out_count)
{
    ...
    for (i = 0, n = 0; i < count; i++, n++) {
        base = t->u.ddr_mem.bank[i];
        size = t->u.ddr_mem.bank[i + count];
        printf("base:0x%llx, size:0x%llx\n", base, size); //Add this line to print
        /* 0~4GB */
        if (base < SZ_4GB) {
            mem[n].base = base;
            mem[n].size = ddr_mem_get_usable_size(base, size);
    ...
}
```

<!-- Source EN PDF p.20, block 171 -->

Après avoir apporté les modifications ci-dessus, recompilez U-Boot et téléchargez-le. Dans le nouveau journal de démarrage U-Boot, il y a la sortie suivante.

<!-- Source EN PDF p.20, block 172 -->

```text
U-Boot 2017.09-g0236dc3682-220712-dirty #hcy (Aug 04 2022 - 10:46:07 +0800)
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM: base:0x0, size:0x40000000 //This line is the output we added
```

<!-- Source EN PDF p.20, block 173 -->

dans

<!-- Source EN PDF p.20, block 174 -->

```text
base:0x0, size:0x40000000
```

<!-- Source EN PDF p.20, block 175 -->

Comme le montre la figure ci-dessous, il y a 1 espace DRAM, l'adresse de base est 0x0 et la taille est 0x40000000.

<!-- Source EN PDF p.20, block 176 -->

![Chiffre technique source — PDF 20](/docs/rockchip-ddr/assets/en-p20-figure1.webp)

<!-- Source EN PDF p.20, block 177 -->

Avant que U-Boot ne démarre le noyau, U-Boot supprime une partie de la mémoire sécurisée et transmet les informations de capacité DDR au noyau comme suit.

<!-- Source EN PDF p.20, block 178 -->

```text
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000) //After removing the secure memory
block
Adding bank: 0x09400000 - 0x40000000 (size: 0x36c00000) //After removing the secure memory
block
Total: 1182.666 ms
Starting kernel ...
[ 0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

<!-- Source EN PDF p.21, block 179 -->

2\. Après avoir compris la méthode de description des informations de capacité DDR ci-dessus, vous pouvez les modifier.

<!-- Source EN PDF p.21, block 180 -->

Supposons qu'un morceau d'espace DRAM soit ajouté au système, comme indiqué dans la position de la Région 1 dans la figure ci-dessous. Vous pouvez apporter les modifications suivantes :

<!-- Source EN PDF p.21, block 181 -->

![Chiffre technique source — PDF 21](/docs/rockchip-ddr/assets/en-p21-figure1.webp)

<!-- Source EN PDF p.21, block 182 -->

```text
struct memblock *param_parse_ddr_mem(int *out_count)
{
    ...
    /* extend top ram size */
    if (t->u.ddr_mem.flags & DDR_MEM_FLG_EXT_TOP)
        gd->ram_top_ext_size = t->u.ddr_mem.data[0];
    //Modify DDR capacity information,starting here
    count = 2;
    t->u.ddr_mem.count = count;
    t->u.ddr_mem.bank[0] = 0x0; //Region 0 base address
    t->u.ddr_mem.bank[0 + count] = 0x40000000 - 0x0; //Region 0 size
    t->u.ddr_mem.bank[1] = 0x70000000; //Region 1 base address
    t->u.ddr_mem.bank[1 + count] = 0x80000000 - 0x70000000; //Region 1 size
    t->u.ddr_mem.hash = 0;
    ///Modify DDR capacity information, end here
    /* normal ram size */
    count = t->u.ddr_mem.count;
    mem = calloc(count + MEM_RESV_COUNT, sizeof(*mem));
    if (!mem) {
        printf("Calloc ddr memory failed\n");
        return 0;
    }
    ...
    for (i = 0, n = 0; i < count; i++, n++) {
        base = t->u.ddr_mem.bank[i];
        size = t->u.ddr_mem.bank[i + count];
        printf("base:0x%llx, size:0x%llx\n", base, size);
        /* 0~4GB */
        if (base < SZ_4GB) {
            mem[n].base = base;
            mem[n].size = ddr_mem_get_usable_size(base, size);
    ...
}
```

<!-- Source EN PDF p.22, block 184 -->

Concentrons-nous sur l'analyse du code suivant :

<!-- Source EN PDF p.22, block 185 -->

```text
    count = 2; //Indicates that there are 2 blocks of DRAM space
    t->u.ddr_mem.count = count; //Must be written like this
    t->u.ddr_mem.bank[0] = 0x0;
    t->u.ddr_mem.bank[0 + count] = 0x40000000 - 0x0; //The array index must have "+count"
    //Region base address plus Region size is One group, how many groups there are, must be
the same as the "count" above
    t->u.ddr_mem.bank[1] = 0x70000000;
    t->u.ddr_mem.bank[1 + count] = 0x80000000 - 0x70000000; //The array index must have
"+count"
    t->u.ddr_mem.hash = 0; //Must be written like this
```

<!-- Source EN PDF p.22, block 186 -->

Recompilez U-Boot et téléchargez-le. Dans le nouveau journal de démarrage, vous pouvez voir que les modifications ont pris effet.

<!-- Source EN PDF p.22, block 187 -->

```text
...
U-Boot 2017.09-g0236dc3682-220712-dirty #hcy (Aug 04 2022 - 10:46:07 +0800)
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM: base:0x0, size:0x40000000
base:0x70000000, size:0x10000000 //this is what we have added
...
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x09400000 - 0x40000000 (size: 0x36c00000)
Adding bank: 0x70000000 - 0x80000000 (size: 0x10000000) //this is what we have added
Total: 1182.666 ms
Starting kernel ...
[ 0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

<!-- Source EN PDF p.22, block 188 -->

Si le client ne dispose toujours que d’une seule DRAM, mais souhaite modifier la taille à 0x80000000, il peut ajouter le code suivant.

<!-- Source EN PDF p.23, block 189 -->

```text
count = 1; //Indicates that there is 1 block
t->u.ddr_mem.count = count; //Must be written like this
t->u.ddr_mem.bank[0] = 0x0;
t->u.ddr_mem.bank[0 + count] = 0x80000000 - 0x0; //The array index must have "+count"
t->u.ddr_mem.hash = 0; //Must be written like this
```

<!-- Source EN PDF p.23, block 190 -->

== Note : La capacité DRAM ne peut pas être augmentée à volonté, car sans un véritable stockage, le système sera anormal. En général, la taille est changée pour être plus petite aux fins d'évaluation. Region1 est ajouté à l'exemple ici pour faciliter la compréhension.

<!-- Source EN PDF p.23, block 191 -->

### 1.11 Vérifier la fréquence DDR {#111-check-ddr-frequency}

<!-- Source EN PDF p.23, block 192 -->

par devfreq

<!-- Source EN PDF p.23, block 193 -->

Si la fonction de mise à l'échelle de la fréquence DDR est activée, la fréquence DDR actuelle peut être obtenue via les nœuds suivants

<!-- Source EN PDF p.23, block 194 -->

```text
cat /sys/class/devfreq/dmc/cur_freq
```

<!-- Source EN PDF p.23, block 195 -->

```text
console:/ # cat /sys/class/devfreq/dmc/cur_freq
780000000
```

<!-- Source EN PDF p.23, block 196 -->

par clk_summary

<!-- Source EN PDF p.23, block 197 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep scmi_clk_ddr
```

<!-- Source EN PDF p.23, block 198 -->

ou

<!-- Source EN PDF p.23, block 199 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep sclk_ddrc
```

<!-- Source EN PDF p.23, block 200 -->

ou

<!-- Source EN PDF p.23, block 201 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep sclk_ddr
```

<!-- Source EN PDF p.23, block 202 -->

Cela dépend de la version du noyau.

<!-- Source EN PDF p.23, block 203 -->

```text
console:/ # cat /sys/kernel/debug/clk/clk_summary | grep scmi_clk_ddr
scmi_clk_ddr 0 0 0 2736000000 0 0 50000
/*2736000000 is the DDR frequency in Hz, that is, 2736MHz*/
```

<!-- Source EN PDF p.23, block 204 -->

### 1.12 Comment modifier la fréquence DDR {#112-how-to-modify-ddr-frequency}

<!-- Source EN PDF p.23, block 205 -->

Il existe 2 stratégies dans le noyau : la mise à l'échelle de la fréquence du scénario et la mise à l'échelle de la fréquence de chargement. Le fonctionnement entre le noyau 4.4 (et versions ultérieures) et le noyau 3.10 présente quelques différences.

<!-- Source EN PDF p.23, block 206 -->

noyau 4.4 et versions ultérieures :

<!-- Source EN PDF p.24, block 207 -->

Par exemple, la fréquence de DDR est définie par SYS_STATUS_XXX si la fonction de réglage de la fréquence de charge est désactivée.Au contraire, la fonction de réglage de la fréquence de charge est activée, elle augmente ou réduit la fréquence en fonction du statut réel de DDR et de la valeur définie de upthreshold/downdifférentielle, mais la fréquence ne sera pas inférieure à la valeur de SYS_STATUS_XXX.

<!-- Source EN PDF p.24, block 208 -->

Moyens de calibrage de fréquence de charge : La fréquence dépend de l'état de charge dans tous les scénarios, mais plus que la valeur définie de SYS_STATUS_XXX .Seul le SYS_STATUS_NORMAL spécial est remplacé par la valeur de fréquence de charge, et la fréquence la plus basse a été contrôlée par auto-min-freq au lieu de SYS_STATUS_NORMAL .

<!-- Source EN PDF p.24, block 209 -->

noyau 3.10 :

<!-- Source EN PDF p.24, block 210 -->

Signification de la fréquence du scénario : Entrée du scénario spécifique, changement de fréquence DDR à la valeur de SYS_STATUS_XXX et plus aucun changement si la fonction de mise à l'échelle de fréquence de charge est activée.

<!-- Source EN PDF p.24, block 211 -->

Par définition, la fréquence de charge est utilisée pour remplacer le scénario SYS_STATUS_NORMAL, la fréquence DDR dépend de l'état de charge uniquement dans SYS_STATUS_NORMAL.

<!-- Source EN PDF p.24, block 212 -->

Pour modifier la fréquence DDR, elle doit toujours être gérée séparément par branche du noyau.

<!-- Source EN PDF p.24, block 213 -->

PX30S/RK3326S, voir "Sélection de fréquences de DDR PX30S/RK3326S" à l'arrière

<!-- Source EN PDF p.24, block 214 -->

Les plateformes répertoriées au chapitre « Plateforme avec bac DDR 4 points de fréquence », voir « Plateforme avec bac DDR 4 points de fréquence, sa sélection de fréquence DDR » au dos

<!-- Source EN PDF p.24, block 215 -->

Pour le noyau 4.4, il faut obtenir le noeud dmc en dts. Par exemple, le noeud dmc dans RK3399 EVB est dans arch/arm64/boot/dts/rockchip/rk3399-evb.dtsi et arch/arm64/boot/dts/rockchip/rk3399.dtsi

<!-- Source EN PDF p.24, block 216 -->

```text
&dmc {
    status = "okay";
    center-supply = <&vdd_center>;
    upthreshold = <40>;
    downdifferential = <20>;
    system-status-freq = <
        /*system status freq(KHz)*/
        SYS_STATUS_NORMAL 800000
        SYS_STATUS_REBOOT 528000
        SYS_STATUS_SUSPEND 200000
        SYS_STATUS_VIDEO_1080P 200000
        SYS_STATUS_VIDEO_4K 600000
        SYS_STATUS_VIDEO_4K_10B 800000
        SYS_STATUS_PERFORMANCE 800000
        SYS_STATUS_BOOST 400000
        SYS_STATUS_DUALVIEW 600000
        SYS_STATUS_ISP 600000
    >;
    /* Each line is used as a group of data, "min_bw "and "max_bw" represent the bandwidth
requirement corresponded by vop.When the requirement value fallling between the range of
"min_bw" and "max_bw", the DDR frequency needs to increase the frequency specified by
"freq", and is valid at "auto-freq-en=1" */
    vop-bw-dmc-freq = <
    /* min_bw(MB/s) max_bw(MB/s) freq(KHz) */
        0 577 200000
        578 1701 300000
        1702 99999 400000
    >;
    auto-min-freq = <200000>;
};
```

<!-- Source EN PDF p.25, block 218 -->

```text
dmc: dmc {
    compatible = "rockchip,rk3399-dmc";
    devfreq-events = <&dfi>;
    interrupts = <GIC_SPI 1 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru SCLK_DDRCLK>;
    clock-names = "dmc_clk";
    ddr_timing = <&ddr_timing>;
    /* DDR utilization exceeds 40%, starts to increase frequency when "auto-freq-en=1 " */
    upthreshold = <40>;
    /* DDR utilization less than 20%, start to reduce frequency when "auto-freq-en=1 " */
    downdifferential = <20>;
    system-status-freq = <
    /*system status freq(KHz)*/
    /* It is valid when "auto-freq-en=0". It indicates that this scene is in common use
except for the following scenes */
    SYS_STATUS_NORMAL 800000
    /* It means the DDR frequency before reboot. When auto-freq-en=1, this frequency will be
used as the min value and increased according to the load status */
    SYS_STATUS_REBOOT 528000
    /* It means the DDR frequency at early suspend. When auto-freq-en=1, this frequency will
be used as the min value and increased according to the load status */
    SYS_STATUS_SUSPEND 200000
    /* It means the DDR frequency at playing 1080P video.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_1080P 300000
    /* It means the DDR frequency at playing 4K video When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_4K 600000
    /* It means the DDR frequency at playing 4K 10bit video. When auto-freq-en=1, this
frequency will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_4K_10B 800000
    /* It means the DDR frequency at performance mode.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_PERFORMANCE 800000
    /* It means the DDR frequency at touching,getting higher frequency from low in order to
improve touching respond.When auto-freq-en=1, this frequency will be used as the min value
and increased according to the load status */
    SYS_STATUS_BOOST 400000
    /* It means the DDR frequency at dual display mode.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_DUALVIEW 600000
    /* It means the DDR frequency at ISP mode.When auto-freq-en=1, this frequency will be
used as the min value and increased according to the load status */
    SYS_STATUS_ISP 600000
    >;
    /* When auto-freq-en=1, this frequency will be used as the min value of
SYS_STATUS_NORMAL scenario */
    auto-min-freq = <400000>;
    /* The value equals to 1,which indicates this function is on, to 0,which means off.If it
is on, "SYS_STATUS_NORMAL" will be taken by the load frequency completely and the lowest
frequency is" auto-min-freq" instead of "SYS_STATUS_NORMAL".That means,it takes the
frequency defined by this scene as the lowest frequency and the system will increase or
reduece DDR frequency through "upthreshold/downdifferential" according to DDR utilization */
    auto-freq-en = <1>;
    status = "disabled";
};
```

<!-- Source EN PDF p.26, block 220 -->

== Note 1 == : Kernel 4.4 tension de fréquence est différente du noyau 3.10, il ne fonctionne dans cette fréquence que lorsque la fréquence est égale à opp-hz listé par dmc_opp_table .Si la fréquence inférieure à opp-hz , compatible avec lui vers le haut, autrement, il dépasse opp-hz la limite supérieure, il sera limité par opp-hz . Donc, si vous ne voulez pas être contrôlé, vous devriez vous préoccuper de dmc_opp_table .

<!-- Source EN PDF p.26, block 221 -->

```text
dmc_opp_table: opp-table3 {
    opp-200000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <200000000>;
        opp-microvolt = <825000>; //vdd_center voltage
    };
    ...
    opp-800000000 {
        opp-hz = /bits/ 64 <800000000>;
        opp-microvolt = <900000>;
    };
};
```

<!-- Source EN PDF p.26, block 222 -->

Après avoir compris la signification de chaque configuration, modifiez la définition de fréquence correspondante en fonction de la scène que vous devez modifier. Si auto-freq-en=1 , il n'est pas bon de contrôler la fréquence. Si la réduction de la fréquence doit localiser un problème, vous pouvez définir la valeur de fréquence automatique sur 0, puis modifier la valeur de fréquence définie par chaque scène pour atteindre votre objectif.

<!-- Source EN PDF p.26, block 223 -->

== Notes 2 ==Pour les plateformes RK3399 LPDDR4 et RV1126, la fréquence prise en charge par l'échelle de fréquence DDR a été déterminée au stade du chargeur, et ces fréquences seront imprimées à travers le port série au cours de l'étape de initialisation DDR, et les fréquences du noyau définies par dmc_opp_table doivent lui correspondre.

<!-- Source EN PDF p.26, block 224 -->

En prenant par exemple RV1126, les fréquences DDR imprimées dans l'étape de chargeur sont 328MHz, 528MHz, 784MHz et 924MHz, donc dmc_opp_table ne peut définir que ces quatre fréquences.

<!-- Source EN PDF p.26, block 225 -->

```text
change to: 328MHz
change to: 528MHz
change to: 784MHz
change to: 924MHz(final freq)
```

<!-- Source EN PDF p.26, block 226 -->

```text
dmc_opp_table: dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <800000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <800000>;
    };
    opp-784000000 {
        opp-hz = /bits/ 64 <784000000>;
        opp-microvolt = <800000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <800000>;
    };
};
```

<!-- Source EN PDF p.27, block 228 -->

Si les fréquences définies par dmc_opp_table et le chargeur sont incohérents, un problème d'inadéquation de fréquence se produira lorsque le pilote dmc du noyau effectuera une échelle de fréquence DDR. Le log est comme suit.

<!-- Source EN PDF p.27, block 229 -->

```text
rockchip-dmc dmc: Get wrong frequency, Request 1056000000, Current 924000000
```

<!-- Source EN PDF p.27, block 230 -->

Pour kernel3.10, il faut trouver le nœud clk_ddr_dvfs_table dans dts. Par exemple, le dernier nœud du SDK RK3288, clk_ddr_dvfs_table, se trouve dans arch/arm/boot/dts/rk3288-tb_8846.dts .

<!-- Source EN PDF p.27, block 231 -->

```text
&clk_ddr_dvfs_table {
    /* The logic voltage corresponding to the DDR frequency, if the frequency in "freq-
table" or "bd-freq-table" is larger than the maximum frequency here, the corresponding
voltage cannot be found and can not switched to the corresponding frequency. At this time,
you need to add frequency voltage table here */
    operating-points = <
        /* KHz uV */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    freq-table = <
        /*status freq(KHz)*/
        /* It is valid only when "auto-freq-en=0".And it indicates that this scene is common
use scene except for the following scenes */
        SYS_STATUS_NORMAL 400000
        /* DDR frequency at the early suspend */
        SYS_STATUS_SUSPEND 200000
        /* DDR frequency at playing 1080P video */
        SYS_STATUS_VIDEO_1080P 240000
        /* DDR frequency at playing 4K video */
        SYS_STATUS_VIDEO_4K 400000
        /* DDR frequency at playing 60FPS video */
        SYS_STATUS_VIDEO_4K_60FPS 400000
        /* DDR frequency at performance mode */
        SYS_STATUS_PERFORMANCE 528000
        /* DDR frequency at dual display */
        SYS_STATUS_DUALVIEW 400000
        /* DDR frequency at touching,getting higher frequency from low in order to improve
touching respond */
        SYS_STATUS_BOOST 324000
        /* DDR frequency at ISP */
        SYS_STATUS_ISP 400000
        >;
    bd-freq-table = <
        /* bandwidth freq */
        5000 800000
        3500 456000
        2600 396000
        2000 324000
    >;
    /* After the load frequency scaling turned on,where the "SYS_STATUS_NORMAL" scenario, it
will switch between several frequencies listed by this table according to the DDR bandwidth
utilization */
    auto-freq-table = <
        240000
        324000
        396000
        528000
        >;
    /* The value equals to "1", indicating that the load frequency conversion function is
enabled; equals to 0, means disabled. After the load frequency conversion function turning
on, the "SYS_STATUS_NORMAL" scene frequency scaling will be completely replaced by the load
scaling frequency */
    auto-freq=<1>;
    /*
     * 0: use standard flow
     * 1: vop dclk never divided
     * 2: vop dclk always divided
     */
    vop-dclk-mode = <0>;
    status="okay";
};
```

<!-- Source EN PDF p.28, block 233 -->

Après avoir compris la signification de chaque configuration, modifiez la définition de fréquence correspondante en fonction de la scène que vous devez modifier. Si auto-freq-en=1 , il n'est pas bon de contrôler la fréquence. Si la réduction de la fréquence doit localiser un problème, vous pouvez définir la valeur de fréquence automatique sur 0, puis modifier la valeur de fréquence définie par chaque scène pour atteindre votre objectif.

<!-- Source EN PDF p.28, block 234 -->

==Remarque : vous devez vous assurer que la tension peut fonctionner à cette fréquence==. Pour savoir comment modifier la tension, voir le chapitre "Comment modifier la tension correspondant à une certaine fréquence DDR".

<!-- Source EN PDF p.28, block 235 -->

Pour le noyau3.10, il faut trouver le dvfs_ddr_table dans le document de la carte borad-\*\*.c . Par exemple, RK3066 SDK dvfs_ddr_table est dans arch/arm/mach-rk30/board-rk30-sdk.c .

<!-- Source EN PDF p.29, block 236 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    /* DDR frequency at the early suspend */
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    /* DDR frequency at playing video */
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    /* it indicates that this scene is common use scene except for above two scenes */
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.29, block 237 -->

Le noyau 3.0 n'a que 3 scènes. La fréquence de DDR à modifier est dans "200 \* 1000" de . frequency et l'unité de fréquence ici est KHz. La chaîne "+ DDR_FREQ_SUSPEND" peut être ignorée.

<!-- Source EN PDF p.29, block 238 -->

==Remarque : vous devez vous assurer que la tension peut fonctionner à cette fréquence==. Pour savoir comment modifier la tension, voir le chapitre "Comment modifier la tension correspondant à une certaine fréquence DDR".

<!-- Source EN PDF p.29, block 239 -->

#### 1.12.1 RK3399 LPDDR4 prend en charge la méthode de modification 928MHz {#1121-rk3399-lpddr4-supports-928mhz-modification-method}

<!-- Source EN PDF p.29, block 240 -->

1\. Modifier le fichier RKBOOT/RK3399MINIALL.ini dans le répertoire rkbin, sélectionner le fichier de bin DDR 933MHz et emballer le chargeur.

<!-- Source EN PDF p.29, block 241 -->

```text
diff --git a/RKBOOT/RK3399MINIALL.ini b/RKBOOT/RK3399MINIALL.ini
index d8e71dd7..3e20f255 100755
--- a/RKBOOT/RK3399MINIALL.ini
+++ b/RKBOOT/RK3399MINIALL.ini
@@ -5,7 +5,7 @@ MAJOR=1
 MINOR=26
 [CODE471_OPTION]
 NUM=1
-Path1=bin/rk33/rk3399_ddr_800MHz_v1.27.bin
+Path1=bin/rk33/rk3399_ddr_933MHz_v1.27.bin
 Sleep=1
 [CODE472_OPTION]
 NUM=1
@@ -14,7 +14,7 @@ Path1=bin/rk33/rk3399_usbplug_v1.26.bin
 NUM=2
 LOADER1=FlashData
 LOADER2=FlashBoot
-FlashData=bin/rk33/rk3399_ddr_800MHz_v1.27.bin
+FlashData=bin/rk33/rk3399_ddr_933MHz_v1.27.bin
 FlashBoot=bin/rk33/rk3399_miniloader_v1.26.bin
 [OUTPUT]
 PATH=rk3399_loader_v1.27.126.bin
```

<!-- Source EN PDF p.29, block 242 -->

Après avoir téléchargé le fichier du chargeur de pack dans la machine, vous pouvez voir dans le journal imprimé par le port série que le chargeur prend en charge cinq mises à l'échelle de fréquence : 416MHz, 856MHz, 328MHz, 666MHz et 928MHz. La fréquence DDR actuelle est 856MHz.

<!-- Source EN PDF p.30, block 243 -->

```text
DDR Version 1.27 20211018
In
...
support 416 856 328 666 928 MHz, current 856MHz
OUT
```

<!-- Source EN PDF p.30, block 244 -->

2\. Modifier le noeud dts dmc_opp_table du noyau et modifier le statut = "désactivé" dans la table opp- 928000000 en statut ="OK" , ou le supprimer directement.

<!-- Source EN PDF p.30, block 245 -->

```text
                opp-928000000 {
                        opp-hz = /bits/ 64 <928000000>;
                        opp-microvolt = <900000>;
- status = "disabled";
                };
```

<!-- Source EN PDF p.30, block 246 -->

3\. Modifier le noeud dts dmc du noyau et changer tous les "856000" dans le tableau system-status-freq en "928000", ou se référer à ce document Le chapitre "Comment modifier la fréquence de DDR" décrit l'échelle de fréquences de scénarios SYS_STATUS_XXX liée au scénario, qui peut être modifiée sélectivement selon les exigences de bande passante de DDR de différents scénarios dans le projet réel.

<!-- Source EN PDF p.30, block 247 -->

#### 1.12.2 Sélection de fréquences de DDR PX30S/RK3326S {#1122-px30srk3326s-ddr-frequency-selection}

<!-- Source EN PDF p.30, block 248 -->

Pour la plateforme RK3326S/PX30S, seuls 4 points de fréquence sont pris en charge. Ils sont configurés par le noeud ddrx_params dans arch/arm64/boot/dts/rockchip/px30s-dram-default-timing.dtsi et px30s_dmc_opp_table dans arch/arm64/boot/dts/rockchip/px30.dtsi .

<!-- Source EN PDF p.30, block 249 -->

Pour le nœud ddrx_params, si DDR3 par exemple, doit configurer le freq_0, freq_1, freq_2, freq_3 dans ddr3_params. Si DDR4, doit configurer le freq_0, freq_1, freq_2, freq_3 dans ddr4_params.

<!-- Source EN PDF p.30, block 250 -->

Pour le nœud px30s_dmc_opp_table, tous les types de DDR sont partagés avec une seule table de fréquence. La fréquence d'activation doit correspondre aux freq_0, freq_1, freq_2, freq_3 dans ddrx_params. Par exemple, si LPDDR4, la fréquence activée de px30s_dmc_opp_table doit correspondre à freq_0, freq_1, freq_2, freq_3 dans lpddr4_params. La configuration est la suivante:

<!-- Source EN PDF p.30, block 251 -->

```text
px30s_dmc_opp_table: px30s-dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <1000000>;
    };
    opp-666000000 {
        opp-hz = /bits/ 64 <666000000>;
        opp-microvolt = <1000000>;
    };
    opp-786000000 {
        opp-hz = /bits/ 64 <786000000>;
        opp-microvolt = <1000000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <1000000>;
    };
    /* 1056M only for LP4 */
    opp-1056000000 {
        opp-hz = /bits/ 64 <1056000000>;
        opp-microvolt = <1000000>;
        status = "disabled";
    };
};
```

<!-- Source EN PDF p.31, block 253 -->

```text
/ {
    ...
    lpddr4_params: lpddr4-params {
        ...
        /* freq info, freq_0 is final frequency, unit: MHz */
        freq_0 = <924>;
        freq_1 = <328>;
        freq_2 = <666>;
        freq_3 = <786>;
        ...
    };
};
```

<!-- Source EN PDF p.31, block 254 -->

Si le LPDDR4 doit exécuter 1056 MHz, vous devez changer l'une des valeurs de fréquence de freq_0, freq_1, freq_2, freq_3 dans lpddr4_params à 1056. De plus, le nœud px30s_dmc_opp_table devrait désactiver les anciens points de fréquence et ajouter 1056000000 points de fréquence.

<!-- Source EN PDF p.31, block 255 -->

La nouvelle configuration est la suivante :

<!-- Source EN PDF p.31, block 256 -->

```text
px30s_dmc_opp_table: px30s-dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <1000000>;
    };
    opp-666000000 {
        opp-hz = /bits/ 64 <666000000>;
        opp-microvolt = <1000000>;
    };
    opp-786000000 {
        opp-hz = /bits/ 64 <786000000>;
        opp-microvolt = <1000000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <1000000>;
        status = "disabled";
    };
    /* 1056M only for LP4 */
    opp-1056000000 {
        opp-hz = /bits/ 64 <1056000000>;
        opp-microvolt = <1000000>;
    };
};
```

<!-- Source EN PDF p.32, block 258 -->

```text
/ {
    ...
    lpddr4_params: lpddr4-params {
        ...
        /* freq info, freq_0 is final frequency, unit: MHz */
        freq_0 = <1056>;
        freq_1 = <328>;
        freq_2 = <666>;
        freq_3 = <786>;
        ...
    };
};
```

<!-- Source EN PDF p.32, block 259 -->

#### 1.12.3 Plateforme avec bac DDR 4 points de fréquence, sa sélection de fréquence DDR {#1123-platform-with-4-frequency-points-ddr-bin-its-ddr-frequency-selection}

<!-- Source EN PDF p.32, block 260 -->

Les plateformes énumérées au chapitre "Platform avec 4 points de fréquence DDR bin", à l'exclusion de RV1126, toutes les autres plateformes sont compatibles avec les méthodes décrites dans cette section.

<!-- Source EN PDF p.32, block 261 -->

Le chargeur de ces plateformes change la fréquence 4 fois et enregistre les résultats d'entraînement des fréquences correspondantes.

<!-- Source EN PDF p.32, block 262 -->

Les F1, F2, F3 et F0 suivants sont ces quatre fréquences. La valeur par défaut est de quitter avec F0.

<!-- Source EN PDF p.32, block 263 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies*/
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.32, block 264 -->

Pour ces plateformes, bien que la fréquence prise en charge par l'échelle de fréquence DDR soit également déterminée au stade de charge, le pilote dmc du noyau obtiendra automatiquement la valeur de fréquence DDR prise en charge, de sorte qu'il n'y a pas de problème de correspondance de fréquence dmc_opp_table. Les nœuds dmc du noyau pour ces plateformes sont les suivants:

<!-- Source EN PDF p.32, block 265 -->

```text
dmc: dmc {
    ...
    system-status-freq = <
    /*system status freq(KHz)*/
    SYS_STATUS_NORMAL DMC_FREQ_LEVEL_MID_HIGH
    SYS_STATUS_REBOOT DMC_FREQ_LEVEL_MID_LOW
    ...
    SYS_STATUS_SUSPEND DMC_FREQ_LEVEL_LOW
    ...
    SYS_STATUS_PERFORMANCE DMC_FREQ_LEVEL_HIGH
    ...
    >;
    ...
};
```

<!-- Source EN PDF p.33, block 267 -->

Les fréquences correspondant à chaque scène ne sont plus des fréquences directes, mais des définitions telles que DMC_FREQ_LEVEL_HIGH. Ces définitions peuvent correspondre automatiquement aux 4 fréquences du chargeur. Si vous utilisez la méthode « Modifiez le fichier de bin DDR » pour modifier 4 fréquences, DMC_FREQ_LEVEL_HIGH et d'autres définitions peuvent automatiquement changer pour les 4 fréquences modifiées. En prenant comme exemple les quatre fréquences ci-dessus du chargeur de démarrage, la relation correspondante est la suivante:

<!-- Source EN PDF p.33, block 268 -->

| Définition des macros | fréquence | illustrer |
|---|---|---|
| DMC_FREQ_LEVEL_HIGH | F0 2112MHz | Fréquence la plus élevée |
| DMC_FREQ_LEVEL_MID_HIGH | F3 1560MHz | sub-haute fréquence |
| DMC_FREQ_LEVEL_MID_LOW | F2 1068MHz | sous-basse fréquence |
| DMC_FREQ_LEVEL_LOW | F1 528MHz | fréquence la plus basse |

<!-- Source EN PDF p.33, block 269 -->

Pour modifier les valeurs de fréquence correspondant à F0, F1, F2 et F3, veuillez vous référer à « Modifier le fichier bin DDR ».

<!-- Source EN PDF p.33, block 270 -->

Pour modifier la fréquence correspondant au scénario, comme SYS_STATUS_NORMAL ou SYS_STATUS_REBOOT, remplacer la fréquence correspondante par une de DMC_FREQ_LEVEL_HIGH, DMC_FREQ_LEVEL_MID_HIGH, DMC_FREQ_LEVEL_MID_LOW ou DMC_FREQ_LEVEL_LOW.

<!-- Source EN PDF p.33, block 271 -->

### 1.13 Comment modifier la tension correspondant à une certaine fréquence DDR {#113-how-to-modify-the-voltage-corresponding-to-a-certain-ddr-frequency}

<!-- Source EN PDF p.33, block 272 -->

Si vous souhaitez localiser un bug en modifiant la tension par commande, utilisez la méthode suivante : Versions après le noyau 4.4 : Vous pouvez ajuster directement la tension d'un certain régulateur via le nœud /sys/kernel/debug/regulator/. La fréquence DDR doit être fixée en premier, sinon la tension de régulation ici entrera en conflit avec la tension de régulation de la mise à l'échelle de la fréquence DDR. Chapitre de référence à fréquence fixe DDR "Comment réparer la fréquence DDR".

<!-- Source EN PDF p.33, block 273 -->

Prenons l'exemple de la tension de régulation 3588 :

<!-- Source EN PDF p.33, block 274 -->

```text
cat /sys/kernel/debug/regulator/vdd_ddr_s0/voltage
echo 700000 > /sys/kernel/debug/regulator/vdd_ddr_s0/voltage
```

<!-- Source EN PDF p.34, block 275 -->

Les régulateurs qu'il faut ajuster pour modifier la tension correspondant à la fréquence DDR sur chaque plateforme sont les suivants :

<!-- Source EN PDF p.34, block 276 -->

| Plateforme | Nœuds qui doivent être ajustés |
|---|---|
| RK3308/RK3308B | "vdd_core" ou "vdd_log" |
| RK3576 | "vdd_logic_s0" et "vdd_ddr_s0" |
| RK3588 | "vdd_log_s0" et "vdd_ddr_s0" |
| Autre SOC | "vdd_center" ou "vdd_logic" |

<!-- Source EN PDF p.34, block 277 -->

noyau 4.4 : Vous devez compiler le noyau, sélectionnez l'option "pm_tests" (faire ARCH=arm64 menuconfig - > Drivers device -> SOC (System On Chip) Drivers spécifiques -> Support Rockchip pm_test )

<!-- Source EN PDF p.34, block 278 -->

noyau 3.10 : Vous devez compiler le noyau, ouvrir l'option "pm_tests" (make menuconfig ->Type de système -> /sys/pm_tests/ support ).

<!-- Source EN PDF p.34, block 279 -->

La commande pour modifier la tension DDR est :

<!-- Source EN PDF p.34, block 280 -->

RK3399

<!-- Source EN PDF p.34, block 281 -->

```text
echo set vdd_center 900000 > /sys/pm_tests/clk_volt
```

<!-- Source EN PDF p.34, block 282 -->

Autre puce

<!-- Source EN PDF p.34, block 283 -->

```text
echo set vdd_logic 1200000 > /sys/pm_tests/clk_volt
```

<!-- Source EN PDF p.34, block 284 -->

S'il n'y a pas de "pm_tests" ou si la commande ne peut pas répondre aux exigences, vous devez modifier le firmware du noyau comme suit:

<!-- Source EN PDF p.34, block 285 -->

Pour le noyau 4.4, vous devez trouver le nœud dmc_opp_table dans dts. Par exemple, le nœud d'EVB de RK3399 est dans arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi ,RK3368 est dans arch/arm64/boot/dts/rockchip/rk3368.dtsi

<!-- Source EN PDF p.34, block 286 -->

Prenez RK3399 comme exemple:

<!-- Source EN PDF p.34, block 287 -->

```text
/* it runs in this frequency only when frequency equals to "opp-hz"listed by
"dmc_opp_table".If the frequency less than "opp-hz", the frequency will getting
higher,otherwise, it exceeds "opp-hz" the upper limited,it will restricted by "opp-hz".It is
different from kernel 3.10 */
dmc_opp_table: opp-table3 {
    compatible = "operating-points-v2";
    opp-200000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <200000000>;
        opp-microvolt = <825000>; //vdd_center voltage
    };
    opp-300000000 {
        opp-hz = /bits/ 64 <300000000>;
        opp-microvolt = <850000>;
    };
    opp-400000000 {
        opp-hz = /bits/ 64 <400000000>;
        opp-microvolt = <850000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <900000>;
    };
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <900000>;
    };
    opp-800000000 {
        opp-hz = /bits/ 64 <800000000>;
        opp-microvolt = <900000>;
    };
};
```

<!-- Source EN PDF p.35, block 289 -->

Prenez RK3368 comme exemple:

<!-- Source EN PDF p.35, block 290 -->

```text
/* it runs in this frequency only when frequency equals to "opp-hz"listed by
"dmc_opp_table".If the frequency less than "opp-hz", the frequency will getting
higher,otherwise, it exceeds "opp-hz" the upper limited,it will restricted by "opp-hz".It is
different from kernel 3.10 */
dmc_opp_table: opp_table2 {
    compatible = "operating-points-v2";
    opp-192000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <192000000>;
        opp-microvolt = <1100000>; //vdd_logic voltage
    };
    opp-300000000 {
        opp-hz = /bits/ 64 <300000000>;
        opp-microvolt = <1100000>;
    };
    opp-396000000 {
        opp-hz = /bits/ 64 <396000000>;
        opp-microvolt = <1100000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <1100000>;
    };
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <1100000>;
    };
};
```

<!-- Source EN PDF p.36, block 291 -->

La tension en fonction de la fréquence peut être modifiée. Étant donné que le tableau fréquence-tension utilise une tension inférieure ou égale à la fréquence spécifiée, la fréquence ajoutée qui dépasse la fréquence limitée de ce tableau ne peut pas correspondre à la tension appropriée, ce qui empêchera le DDR de passer à la nouvelle fréquence. A ce moment, il faut ajouter un élément fréquence-tension correspondant à la fréquence.

<!-- Source EN PDF p.36, block 292 -->

Pour le noyau 3.10, vous devez trouver le nœud clk_ddr_dvfs_table dans dts, par exemple, RK3288 SDK le dernier clk_ddr_dvfs_table est dans arch/arm/boot/dts/rk3288-tb_8846.dts .

<!-- Source EN PDF p.36, block 293 -->

```text
&clk_ddr_dvfs_table {
    /* This is Frequency-voltage table */
    operating-points = <
        /* KHz uV */
        /* it is show when DDR frequency less than or equals to 200MHz,logic voltage uses
1050mV.Other lines mean the same here */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    ...
    status="okay";
};
```

<!-- Source EN PDF p.36, block 294 -->

La tension en fonction de la fréquence peut être modifiée. Étant donné que le tableau fréquence-tension utilise une tension inférieure ou égale à la fréquence spécifiée, la fréquence ajoutée qui dépasse la fréquence limitée de ce tableau ne peut pas correspondre à la tension appropriée, ce qui empêchera le DDR de passer à la nouvelle fréquence. A ce moment, il faut ajouter un élément fréquence-tension correspondant à la fréquence.

<!-- Source EN PDF p.36, block 295 -->

Pour le noyau 3.0, vous devez modifier dvfs_ddr_table dans le fichier borad-\*\*.c , par exemple, SDK RK3066

<!-- Source EN PDF p.36, block 296 -->

borad-\*\*.c est dans arch/arm/mach-rk30/board-rk30-sdk.c .

<!-- Source EN PDF p.36, block 297 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.36, block 298 -->

Le ".index" dans le dvfs_ddr_table est la tension correspondante, l'unité ici est uV.

<!-- Source EN PDF p.36, block 299 -->

### 1.14 Comment désactiver la mise à l'échelle de fréquence de charge DDR en ne laissant que la mise à l'échelle de fréquence de scène {#114-how-to-disable-the-load-ddr-frequency-scaling-with-leaving-only-the-scene-frequency-scaling}

<!-- Source EN PDF p.36, block 300 -->

Pour les versions 4.4 et suivantes du noyau, vous devez trouver auto-freq-en du noeud dmc dans dts.Par exemple, l'auto-freq-en de RK3399 EVB est dans arch/arm64/boot/dts/rockchip/rk3399.dtsi .

<!-- Source EN PDF p.37, block 301 -->

```text
dmc: dmc {
    compatible = "rockchip,rk3399-dmc";
    ...
    auto-min-freq = <400000>;
    /* Set this value to 0 to close the load DDR Frequency scaling with leaving only the
scene frequency scaling */
    auto-freq-en = <0>;
    ...
};
```

<!-- Source EN PDF p.37, block 302 -->

Pour le noyau 3.10, vous devez trouver le nœud clk_ddr_dvfs_table dans dts, Par exemple, RK3288 EVB clk_ddr_dvfs_table est dans arch/arm/boot/dts/rk3288-tb_8846.dts

<!-- Source EN PDF p.37, block 303 -->

```text
&clk_ddr_dvfs_table {
    ...
    /* Set this value to 0 to close the load DDR Frequency scaling with leaving only the
scene frequency scaling */
    auto-freq=<0>;
    ...
    status="okay";
};
```

<!-- Source EN PDF p.37, block 304 -->

Le noyau 3.0 lui-même ne prend pas en charge la mise à l'échelle de la fréquence de charge, et encore moins sa fermeture.

<!-- Source EN PDF p.37, block 305 -->

### 1.15 Comment réparer la fréquence DDR {#115-how-to-fix-ddr-frequency}

<!-- Source EN PDF p.37, block 306 -->

Si vous souhaitez localiser un bug en corrigeant la fréquence DDR par commande, utilisez la méthode suivante :

<!-- Source EN PDF p.37, block 307 -->

noyau 4.4 et versions ultérieures :

<!-- Source EN PDF p.37, block 308 -->

Obtenez la fréquence de DDR disponible: cat /sys/class/devfreq/dmc/available_frequencies

<!-- Source EN PDF p.37, block 309 -->

Définir la fréquence :

<!-- Source EN PDF p.37, block 310 -->

```text
echo userspace > /sys/class/devfreq/dmc/governor
echo 300000000 > /sys/class/devfreq/dmc/min_freq //This line purposes to prevent the frequency to be set lower than "min_freq", cause operation failed.
echo 300000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

<!-- Source EN PDF p.37, block 311 -->

noyau 3.10 :

<!-- Source EN PDF p.37, block 312 -->

Vous devez compiler le noyau, ouvrir l'option "pm_tests" (make menuconfig ->Type de système -> /sys/pm_tests/ support ) , Correction de la commande de fréquence DDR est

<!-- Source EN PDF p.37, block 313 -->

```text
echo set clk_ddr 300000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.37, block 314 -->

L'unité de fréquence ici est Hz et le paramètre de commande peut être modifié en fonction des besoins.

<!-- Source EN PDF p.37, block 315 -->

Si la méthode ci-dessus n'est pas réalisable, vous pouvez uniquement modifier le code ou le dts.

<!-- Source EN PDF p.37, block 316 -->

Pour les versions du noyau 4.4 et suivantes, si la méthode ci-dessus ne fonctionne pas, c'est généralement parce que la fréquence cible, pas dans le cat /sys/class/devfreq/dmc/available_frequencies .

<!-- Source EN PDF p.38, block 317 -->

La façon de résoudre ce problème est de trouver le fichier dts de niveau de carte et d'ajouter votre fréquence cible dans dmc_opp_table . Par exemple, le tableau RK3399 EVB est dans arch/arm64/boot/dts/rockchip/rk3399- opp.dtsi .Ici, si vous voulez ajouter 666MHz:

<!-- Source EN PDF p.38, block 318 -->

```text
dmc_opp_table: opp-table3 {
compatible = "operating-points-v2";
opp-200000000 {
    opp-hz = /bits/ 64 <200000000>;
    opp-microvolt = <825000>;
};
...
opp-666000000 {
    /* When DDR frequency equals to 666MHz,use this voltage */
    opp-hz = /bits/ 64 <666000000>;
    opp-microvolt = <900000>; //vdd_center voltage
};
opp-800000000 {
    opp-hz = /bits/ 64 <800000000>;
    opp-microvolt = <900000>;
};
};
```

<!-- Source EN PDF p.38, block 319 -->

Après cela, vous pouvez simplement utiliser la commande précédente pour corriger la fréquence.

<!-- Source EN PDF p.38, block 320 -->

Si vous ne souhaitez pas fixer la fréquence en saisissant une commande à la mise sous tension, mais démarrer à une fréquence fixe, modifiez le dts comme ci-dessous :

<!-- Source EN PDF p.38, block 321 -->

Votre fréquence cible est 666MHz. Par exemple, le noeud dmc de la carte RK3399 EVB est en arch/arm64/boot/dts/rockchip/rk3399-evb.dtsi

<!-- Source EN PDF p.38, block 322 -->

```text
/* Here "dfi" status must be "okay", it is due to lagacy code, the dmc node is
restriced by the dfi node. If the "dfi" node is disabled, it will also invalidate the
dmc node. So it is best to keep the status of the "dfi" node consistent with dmc */
&dfi {
    status = "okay";
};
&dmc {
status = "okay";
...
system-status-freq = <
    /*system status freq(KHz)*/
    SYS_STATUS_NORMAL 666000
    /* Remove the rest scenario */
    /*
    SYS_STATUS_REBOOT 528000
    SYS_STATUS_SUSPEND 200000
    SYS_STATUS_VIDEO_1080P 200000
    SYS_STATUS_VIDEO_4K 600000
    SYS_STATUS_VIDEO_4K_10B 800000
    SYS_STATUS_PERFORMANCE 800000
    SYS_STATUS_BOOST 400000
    SYS_STATUS_DUALVIEW 600000
    SYS_STATUS_ISP 600000
    */
>;
...
auto-min-freq = <666000>;
/* The value of "auto-freq-en" shall be 0 to disable load DDR Frequency scaling */
auto-freq-en = <0>;
};
```

<!-- Source EN PDF p.39, block 324 -->

Pour le noyau 3.10, vous devez trouver le nœud clk_ddr_dvfs_table , par exemple, RK3288 SDK clk_ddr_dvfs_table est en arch/arm/boot/dts/rk3288-tb_8846.dts .

<!-- Source EN PDF p.39, block 325 -->

```text
&clk_ddr_dvfs_table {
    operating-points = <
        /* KHz uV */
        /* step 3,if the target frequency exceeds the maximun of this table,you shall add
the voltage table corresponding to the target frequency */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    freq-table = <
        /*status freq(KHz)*/
        /* step 2, Comment out the other scenario,keep "SYS_STATUS_NORMAL" and define it to
you target frequency, for example you need 400MHz as below */
        SYS_STATUS_NORMAL 400000
        /*
        SYS_STATUS_SUSPEND 200000
        SYS_STATUS_VIDEO_1080P 240000
        SYS_STATUS_VIDEO_4K 400000
        SYS_STATUS_VIDEO_4K_60FPS 400000
        SYS_STATUS_PERFORMANCE 528000
        SYS_STATUS_DUALVIEW 400000
        SYS_STATUS_BOOST 324000
        SYS_STATUS_ISP 400000
        */
        >;
    bd-freq-table = <
        /* bandwidth freq */
        5000 800000
        3500 456000
        2600 396000
        2000 324000
    >;
    auto-freq-table = <
        240000
        324000
        396000
        528000
        >;
    /* setp 1，set 0 to disable load DDR Frequency scaling */
    auto-freq=<0>;
    /*
     * 0: use standard flow
     * 1: vop dclk never divided
     * 2: vop dclk always divided
     */
    vop-dclk-mode = <0>;
    status="okay";
};
```

<!-- Source EN PDF p.40, block 327 -->

Seulement 3 étapes peuvent terminer la réparation du micrologiciel de fréquence.

<!-- Source EN PDF p.40, block 328 -->

1\. La partie de fréquence de charge doit être réglée à 0

<!-- Source EN PDF p.40, block 329 -->

2\. Commenter l'autre scénario, garder "SYS_STATUS_NORMAL" et le définir à votre fréquence cible

<!-- Source EN PDF p.40, block 330 -->

3\. Si la fréquence cible dépasse le maximum de ce tableau, vous devez ajouter le tableau de tension correspondant à la fréquence cible.

<!-- Source EN PDF p.40, block 331 -->

Pour le noyau 3.0, vous devez modifier dvfs_ddr_table dans borad-\*\*.c . Par exemple, le borad- \*\**.c de SDK ,RK3066 est en arch/arm/mach-rk30/board-rk30-sdk.c

<!-- Source EN PDF p.40, block 332 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    /* */
    /* step 1. Comment out the other scene with leaving "DDR_FREQ_NORMAL" only */
    //{.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    //{.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    /* step 2, Define "DDR_FREQ_NORMAL" to your target frequency,meanwhile pay attention to
whether the voltage match the frequency or not */
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.40, block 333 -->

Seulement 2 étapes peuvent terminer la réparation du micrologiciel de fréquence.

<!-- Source EN PDF p.40, block 334 -->

1\. Commenter l'autre scène en laissant "DDR_FREQ_NORMAL" seulement

<!-- Source EN PDF p.40, block 335 -->

2\. Définissez "DDR_FREQ_NORMAL" à votre fréquence cible,en veillant à ce que la tension corresponde ou non à la fréquence

<!-- Source EN PDF p.40, block 336 -->

### 1.16 Comment obtenir l'utilisation de la bande passante DDR {#116-how-to-get-the-ddr-bandwidth-utilization}

<!-- Source EN PDF p.40, block 337 -->

Le noyau 4.4 et les versions ultérieures fournissent une commande qui peut afficher l'utilisation totale de la bande passante DDR,

<!-- Source EN PDF p.40, block 338 -->

```text
rk3288:/sys/class/devfreq/dmc # cat load
11@396000000Hz
```

<!-- Source EN PDF p.40, block 339 -->

"11" Indique que l'utilisation actuelle de la bande passante du DDR est de 11 %.

<!-- Source EN PDF p.40, block 340 -->

Rockchip fournit également un fichier exécutable dédié à l'observation de la bande passante DDR. Veuillez vous référer au chapitre « Instructions de Rockchip DDR Bandwidth Tool » pour plus de détails.

<!-- Source EN PDF p.41, block 341 -->

### 1.17 Comment tester la fiabilité du DDR {#117-how-to-test-the-reliability-of-ddr}

<!-- Source EN PDF p.41, block 342 -->

Veuillez consulter le document "DDR-Verification-Process"

<!-- Source EN PDF p.41, block 343 -->

### 1.18 Comment vérifier la fréquence de fonctionnement maximale du DDR {#118-how-to-check-the-maximum-working-frequency-of-ddr}

<!-- Source EN PDF p.41, block 344 -->

1\. Ajoutez d'abord le tableau fréquence-tension à la fréquence correspondante, si vous ne savez pas comment faire, veuillez consulter le chapitre « Comment modifier la fréquence DDR » et « Comment modifier la tension correspondant à une certaine fréquence DDR ».

<!-- Source EN PDF p.41, block 345 -->

2\. Consultez le chapitre « Rockchip DDR DQ Eye Tool Guide » pour confirmer le diagramme oculaire pour les plates-formes qui fournissent des outils de diagramme oculaire.

<!-- Source EN PDF p.41, block 346 -->

3\. Exécutez Google stressapptest de haute fréquence à basse fréquence, lorsque vous obtenez une erreur, réduisez la fréquence et exécutez-le à nouveau. Aucune erreur, vous pouvez l'exécuter plus longtemps. Si cela fonctionne toujours bien, passez à l'étape suivante.

<!-- Source EN PDF p.41, block 347 -->

Google stressapptest dans https://redmine.rock-chips.com/documents/49 -> DDR apparenté information_VerX.XX.7z -> DDR particule verification_DDR fichier de ressources de test-> static_stressapptest Pour plus de détails sur la façon de l'utiliser, voir le chapitre « Guide_DDR_Verification_Process ».

<!-- Source EN PDF p.41, block 348 -->

4\. L'étape précédente a permis de déterminer approximativement la fréquence la plus élevée. Maintenant, lancez un testeur de mémoire. De même, lorsque vous obtenez une erreur, réduisez la fréquence et réexécutez-la. Aucune erreur, vous pouvez courir pendant un moment. Si cela fonctionne toujours bien, vous pouvez confirmer le point de fréquence le plus élevé.

<!-- Source EN PDF p.41, block 349 -->

memtester est à https://redmine.rock-chips.com/documents/49 -> DDR liée information_VerX.XX.7z -> fichier de ressources de recherche de particules de DDR verification_DDR-> static_memtester Pour plus de détails sur la façon de l'utiliser, veuillez consulter le chapitre « Guide_DDR_Verification_Process ».

<!-- Source EN PDF p.41, block 350 -->

"Google stressapptest" est un processus difficile, qui peut rapidement signaler une erreur. Et " memtester " est plus prudent, donc il signale les erreurs plus lentement. Mais « memtester » est principalement destiné au test du signal, peut couvrir la partie qui manque à « google stressapptest ».

<!-- Source EN PDF p.41, block 351 -->

Apparemment, les méthodes ci-dessus sont toutes basées sur le test logiciel, qui permettait d'obtenir rapidement la fréquence maximale. Il n'est pas sûr que le DDR SI actuel puisse répondre à la norme JEDEC à la fréquence maximale, nécessaire pour mesurer le signal et effectuer un test de gravure.

<!-- Source EN PDF p.41, block 352 -->

### 1.19 Comment évaluer le DDR en mode d'auto-rafraîchissement {#119-how-to-judge-ddr-in-self-refresh-mode}

<!-- Source EN PDF p.41, block 353 -->

Il peut être jugé en mesurant les signaux CKE et ne nécessite pas d'oscilloscope à très large bande passante.

<!-- Source EN PDF p.41, block 354 -->

| État CKE | Explication |
|---|---|
| Niveau bas (Temps>7.8us) | en état d'auto-rafraîchissement |
| Haut niveau | en état normal |

<!-- Source EN PDF p.42, block 355 -->

Si le CKE mesuré est une période basse et une période haute, il peut également être considéré comme le tableau ci-dessus, c'est-à-dire qu'il entre en mode d'auto-rafraîchissement et revient à l'état normal après un certain temps.

<!-- Source EN PDF p.42, block 356 -->

Remarque : Le temps pendant lequel CKE est faible doit être supérieur à 7.8 us avant l'entrée d'auto-actualisation, car l'état de mise hors tension a également un CKE faible, mais le temps est inférieur à 7.8 us. S'il vous plaît, ne le confondez pas.

<!-- Source EN PDF p.42, block 357 -->

### 1.20 Comment évaluer le DDR en mode de mise hors tension automatique {#120-how-to-judge-ddr-in-auto-power-down-mode}

<!-- Source EN PDF p.42, block 358 -->

Il peut être jugé en mesurant les signaux CKE et ne nécessite pas d'oscilloscope à très large bande passante.

<!-- Source EN PDF p.42, block 359 -->

| État CKE | Explication |
|---|---|
| Niveau bas (Temps <7.8us) | en état de mise hors tension |
| Haut niveau | en état normal |

<!-- Source EN PDF p.42, block 360 -->

En mode d'alimentation automatique, l'état CKE mesuré est faible pour presque 7.8us (DDR3/DDR4) ou 3.9us (LPDDR2/LPDDR3/ LPDDR4) et élevé pendant une courte période, puis entre en bas niveau pour 7.8us ou 3.9us pour boucle.

<!-- Source EN PDF p.42, block 361 -->

Note: Le temps où le CKE est faible doit être inférieur à 7.8 us(DDR3/DDR4), 3.9us(LPDDR2/LPDDR3/LPDDR4), qui peut être jugé comme une réduction de puissance automatique.

<!-- Source EN PDF p.42, block 362 -->

### 1.21 Désactiver les modes d'auto-rafraîchissement et de mise hors tension {#121-disable-self-refresh-and-power-down-modes}

<!-- Source EN PDF p.42, block 363 -->

Toutes les puces DDR disposent de fonctions d'économie d'énergie de base telles que l'auto-rafraîchissement et la mise hors tension. Ces fonctions sont également activées dans le logiciel pour économiser de l'énergie. Lorsque le DDR est inactif, il entre en mode d'auto-rafraîchissement ou de mise hors tension en fonction du temps d'inactivité.

<!-- Source EN PDF p.42, block 364 -->

Certains clients n'ont pas besoin de la fonction d'économie d'énergie ; ou se soucient uniquement des performances mais pas de la consommation d'énergie ; ou il y a des problèmes avec les fonctions d'auto-rafraîchissement ou de mise hors tension des puces DDR. Vous pouvez désactiver ces modes d'économie d'énergie par la méthode suivante.

<!-- Source EN PDF p.42, block 365 -->

Définissez la valeur de sr_idle dans la figure ci-dessous à 0 pour désactiver la fonction permettant aux puces DDR d'entrer automatiquement rafraîchissement en fonction du temps de ralenti du DDR.

<!-- Source EN PDF p.42, block 366 -->

![Chiffre technique source — PDF 42](/docs/rockchip-ddr/assets/en-p42-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| identifiant uart | 2 |  | — | ID UART ; 0xf désactive la sortie UART |
| uart iomux | 0 |  | — | UART IOMUX |
| débit en bauds uart | 1500000 |  | bps | Prend en charge 115200 ou 1500000 |
| sr_idle | 93 | 0-1023 | 32 clics | Cycles d'horloge DRAM inactifs avant l'auto-actualisation ; 0 désactive |
| pd_idle | 13 | 0-127 | 32 clics | Cycles d'horloge DRAM inactifs avant la mise hors tension ; 0 désactive |

<!-- Source EN PDF p.42, block 367 -->

Définissez la valeur de pd_idle dans la figure ci-dessous à 0 pour désactiver la fonction permettant aux puces DDR d'entrer

<!-- Source EN PDF p.42, block 368 -->

mise hors tension en fonction du temps d'inactivité du DDR.

<!-- Source EN PDF p.43, block 369 -->

![Chiffre technique source — PDF 43](/docs/rockchip-ddr/assets/en-p43-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| identifiant uart | 2 |  | — | ID UART ; 0xf désactive la sortie UART |
| uart iomux | 0 |  | — | UART IOMUX |
| débit en bauds uart | 1500000 |  | bps | Prend en charge 115200 ou 1500000 |
| sr_idle | 93 | 0-1023 | 32 clics | Cycles d'horloge DRAM inactifs avant l'auto-actualisation ; 0 désactive |
| pd_idle | 13 | 0-127 | 32 clics | Cycles d'horloge DRAM inactifs avant la mise hors tension ; 0 désactive |

<!-- Source EN PDF p.43, block 370 -->

### 1.22 Comment ajuster la correction de l'inclinaison de DQ/DQS/CA/CLK {#122-how-to-adjust-the-de-skew-of-dqdqscaclk}

<!-- Source EN PDF p.43, block 371 -->

Principalement en raison de la longueur inégale du routage DDR dans le PCB matériel, l'inclinaison peut être ajustée pour obtenir un effet similaire à la même longueur de routage DDR. La fonction d'inclinaison concerne les unités de retard en série sur la ligne de signal à l'intérieur du DDR PHY. Le retard de chaque ligne de signal peut être modifié en contrôlant le nombre d'unités de retard en série sur chaque ligne de signal via le registre asymétrique.

<!-- Source EN PDF p.43, block 372 -->

#### 1.22.1 Ajustement du redressement dans le noyau {#1221-adjusting-the-de-skew-in-kernel}

<!-- Source EN PDF p.43, block 373 -->

Seulement RK322Xh/RK3328 support modifiant le de-skew dans le noyau. La méthode est de modifier dts.

<!-- Source EN PDF p.43, block 374 -->

Type de puce: RK322xh, RK3328

<!-- Source EN PDF p.43, block 375 -->

Emplacement des codes :

<!-- Source EN PDF p.43, block 376 -->

```text
arch/arm64/boot/dts/rk322xh-dram-default-timing.dtsi
```

<!-- Source EN PDF p.43, block 377 -->

```text
arch/arm64/boot/dts/rk322xh-dram-2layer-timing.dtsi
```

<!-- Source EN PDF p.43, block 378 -->

Si le client souhaite remplacer le fichier ci-dessus par un nouveau fichier, veuillez modifier votre nouveau fichier.

<!-- Source EN PDF p.43, block 379 -->

Méthode de modification :

<!-- Source EN PDF p.43, block 380 -->

Selon les résultats de l'outil publié « outil d'analyse automatique de redressement », sélectionnez la valeur « moyenne » et ajoutez-la à la définition dts correspondante.

<!-- Source EN PDF p.43, block 381 -->

Veuillez, conformément aux instructions de l'outil d'analyse automatique de redressement 3228H. pdf, utiliser « l'outil d'analyse automatique de redressement ».

<!-- Source EN PDF p.43, block 382 -->

#### 1.22.2 Réglage du redressement dans le chargeur {#1222-adjusting-the-de-skew-in-loader}

<!-- Source EN PDF p.43, block 383 -->

Seulement RK3308 support modifiant le de-skew dans chargeur.

<!-- Source EN PDF p.43, block 384 -->

Type de puce: RK3308

<!-- Source EN PDF p.43, block 385 -->

Documents requis :

<!-- Source EN PDF p.43, block 386 -->

outil de numérisation automatique de bureau, 3308_deskew.exe, RK3308_DDRXPXXXXXX_Template_VXX_de-skew.txt, rk3308_ddr_XXXMHz_uartX_mX_vX.XX.bin

<!-- Source EN PDF p.43, block 387 -->

Méthode de modification :

<!-- Source EN PDF p.44, block 388 -->

Selon les résultats de l'outil de numérisation automatique de bureau, sélectionnez la valeur "mid" et ajoutez-la à la définition correspondante dans RK3308_DDRXPXXXXXX_Template_VXX_de-skew.txt. En utilisant 3308_deskew.exe, changez la définition de de-skew sur rk3308_ddrxpxxxxxx_template_vxx_de-skew.txt en rk3308_ddr_xxxmhz_uartx_mx_vx.xx.bin.

<!-- Source EN PDF p.44, block 389 -->

Veuillez suivre les instructions de l'outil d'analyse automatique Deskew. pdf pour utiliser l'outil d'analyse automatique Deskew.

<!-- Source EN PDF p.44, block 390 -->

### 1.23 Exécuter un test de résistance DDR sous U-Boot {#123-run-ddr-stress-test-under-u-boot}

<!-- Source EN PDF p.44, block 391 -->

Sous U-Boot, nous avons porté deux programmes de tests de résistance DDR couramment utilisés, stressapptest et memtester.

<!-- Source EN PDF p.44, block 392 -->

Principalement utilisé pour :

<!-- Source EN PDF p.44, block 393 -->

Lorsque le noyau ne démarre pas, effectuez un test de résistance sur la DDR sous U-Boot pour éliminer les problèmes de DDR.

<!-- Source EN PDF p.44, block 394 -->

Le noyau n'a pas les conditions pour exécuter stressapptest ou memtester.

<!-- Source EN PDF p.44, block 395 -->

Par exemple, s'il y a de nombreux modules incomplets dans le noyau, cela entraînera une instabilité du système et empêchera stressapptest ou memtester de fonctionner pendant une longue période.

<!-- Source EN PDF p.44, block 396 -->

Testez un espace DDR plus grand

<!-- Source EN PDF p.44, block 397 -->

Le noyau ne peut tester que l'espace DDR restant en raison de l'utilisation du système. Les tests sous U-Boot occupent beaucoup moins d'espace et permettent de tester un espace DDR plus grand.

<!-- Source EN PDF p.44, block 398 -->

Spécifier le test d'adresse physique

<!-- Source EN PDF p.44, block 399 -->

#### 1.23.1 test d'application de stress {#1231-stressapptest}

<!-- Source EN PDF p.44, block 400 -->

activer

<!-- Source EN PDF p.44, block 401 -->

make ARCH=arm64 menuconfig ->Interface de ligne de commande -> Outil DDR -> Activer l'outil DDR

<!-- Source EN PDF p.44, block 402 -->

et activer

<!-- Source EN PDF p.44, block 403 -->

make ARCH=arm64 menuconfig ->Interface de ligne de commande -> Outil DDR -> Activer l'outil DDR -> Activer stressapptest pour ddr

<!-- Source EN PDF p.44, block 404 -->

Compilez U-Boot et téléchargez uboot.img.

<!-- Source EN PDF p.44, block 405 -->

Redémarrez l'appareil. Sur le terminal série PC, continuer à appuyer sur les touches CTRL+C jusqu'à ce que U-Boot entre en mode ligne de commande, comme suit

<!-- Source EN PDF p.44, block 406 -->

```text
  pclk_top_root 100000 KHz
  aclk_low_top_root 396000 KHz
Net: No ethernet found.
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.44, block 407 -->

Entrez stressapptest -h et suivez les instructions des paramètres pour tester.

<!-- Source EN PDF p.45, block 408 -->

#### 1.23.2 testeur de mémoire {#1232-memtester}

<!-- Source EN PDF p.45, block 409 -->

activer

<!-- Source EN PDF p.45, block 410 -->

make ARCH=arm64 menuconfig ->Interface de ligne de commande -> Outil DDR -> Activer l'outil DDR

<!-- Source EN PDF p.45, block 411 -->

et activer

<!-- Source EN PDF p.45, block 412 -->

make ARCH=arm64 menuconfig ->Interface de ligne de commande -> Outil DDR -> Activer l'outil DDR -> Activer le testeur de mémoire pour DDR

<!-- Source EN PDF p.45, block 413 -->

Compilez U-Boot et téléchargez uboot.img.

<!-- Source EN PDF p.45, block 414 -->

Redémarrez l'appareil. Sur le terminal série PC, continuer à appuyer sur les touches CTRL+C jusqu'à ce que U-Boot entre en mode ligne de commande, comme suit

<!-- Source EN PDF p.45, block 415 -->

```text
  pclk_top_root 100000 KHz
  aclk_low_top_root 396000 KHz
Net: No ethernet found.
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.45, block 416 -->

Entrez memtester -h et suivez les instructions des paramètres pour tester.

<!-- Source EN PDF p.45, block 417 -->

### 1.24 Activer RK3568 ECC {#124-enable-rk3568-ecc}

<!-- Source EN PDF p.45, block 418 -->

ECC fait référence à Error Correcting Code et DDR ECC effectue la vérification et la correction des erreurs sur les données DDR.

<!-- Source EN PDF p.45, block 419 -->

RK3568 prend en charge SideBand ECC, qui ajoute un fichier DDR à côté du canal de données DDR dédié au stockage des données ECC.

<!-- Source EN PDF p.45, block 420 -->

Son ECC a la capacité de corriger 1 bit et de détecter des erreurs de 2 bits, à savoir SEC/DED ECC (Single Error Correction/Double Error Detection).

<!-- Source EN PDF p.45, block 421 -->

1\. Activer ECC : Tant que DDR_ECC_DQ0-7 a une puce DDR attachée, ECC sera automatiquement activée.

<!-- Source EN PDF p.45, block 422 -->

2\. La fonction de DDR_ECC_DQ0-7: La mise en œuvre de ECC est des données DQ 32 bits + 7 bits ECC.

<!-- Source EN PDF p.45, block 423 -->

DDR_ECC_DQ0-7 est utilisé pour stocker les données de l'ECC calculées à partir de DQ0-DQ31. Par conséquent, une puce DDR supplémentaire doit être attachée dans DDR_ECC_DQ0-7 pour stocker les données de l'ECC.

<!-- Source EN PDF p.45, block 424 -->

3\. Exigences pour la puce de DDR supplémentaire: le type DRAM; nombre de lignes, colonnes, banques; tous doivent être les mêmes que la puce de DDR sur DQ0-31.

<!-- Source EN PDF p.45, block 425 -->

4\. Types de DRAM pris en charge : tous les types de DRAM prennent en charge ECC.

<!-- Source EN PDF p.46, block 426 -->

### 1.25 Comment obtenir les informations DDR ECC dans le noyau {#125-how-to-obtain-ddr-ecc-information-in-the-kernel}

<!-- Source EN PDF p.46, block 427 -->

Les informations de DDR ECC sont dans l'architecture edac du noyau. Pour les plateformes qui prennent en charge la fonction DDR ECC, comme RK3568, et le matériel ont un DDR ECC activé(voir le chapitre "Activer RK3568 ECC" pour plus de détails). Pour obtenir des informations sur le DDR ECC, activez d'abord le module edac en dtsi. Si la plateforme dtsi n'a pas de noeud edac, cela signifie que la plate-forme ne la supporte pas.

<!-- Source EN PDF p.46, block 428 -->

```text
edac: edac {
    ...
    status = "okay";
};
```

<!-- Source EN PDF p.46, block 429 -->

RK EDAC sera enregistré dans le système à l'emplacement suivant :

<!-- Source EN PDF p.46, block 430 -->

```text
sys/devices/system/edac/mc/mc0
or
sys/bus/edac/devices/mc/mc0/
```

<!-- Source EN PDF p.46, block 431 -->

Obtenez le nom RK EDAC :

<!-- Source EN PDF p.46, block 432 -->

```text
# cat sys/devices/system/edac/mc/mc0/mc_name
rk_edac_ecc
```

<!-- Source EN PDF p.46, block 433 -->

Obtenez le nombre d’erreurs corrigibles sur un seul bit (ce) accumulées après ce démarrage :

<!-- Source EN PDF p.46, block 434 -->

```text
# cat sys/devices/system/edac/mc/mc0/ce_count
0
```

<!-- Source EN PDF p.46, block 435 -->

Obtenez le nombre d'erreurs multi-bits non corrigibles (ue) accumulées après ce démarrage :

<!-- Source EN PDF p.46, block 436 -->

```text
# cat sys/devices/system/edac/mc/mc0/ue_count
0
```

<!-- Source EN PDF p.46, block 437 -->

Lorsque le système redémarre, le noyau réinitialisera les modules et compteurs EDAC associés, c'est-à-dire que le nombre d'erreurs précédemment enregistrées sera effacé et le comptage recommencera à zéro.

<!-- Source EN PDF p.46, block 438 -->

### 1.26 Comment injecter des erreurs DDR ECC dans le noyau {#126-how-to-inject-ddr-ecc-errors-in-the-kernel}

<!-- Source EN PDF p.46, block 439 -->

Pour injecter des erreurs DDR ECC dans le noyau, vous devez vous assurer que le fichier DTS (Device Tree Source) de la plate-forme correspondant dans le noyau a le nœud « edac » activé et que le matériel prend en charge DDR ECC.

<!-- Source EN PDF p.46, block 440 -->

```text
edac: edac {
        ...
        status = "okay";
    };
```

<!-- Source EN PDF p.47, block 441 -->

Après le démarrage du système, vous pouvez choisir le type d'erreur DDR ECC à injecter à l'aide du nœud suivant :

<!-- Source EN PDF p.47, block 442 -->

```text
echo ce > /sys/module/rockchip_edac/parameters/edac_poison_mode
echo ue > /sys/module/rockchip_edac/parameters/edac_poison_mode
```

<!-- Source EN PDF p.47, block 443 -->

Le paramètre edac_poison_mode prend en charge les deux valeurs suivantes :

<!-- Source EN PDF p.47, block 444 -->

1\. ce : injecte des erreurs corrigibles sur un seul bit.

<!-- Source EN PDF p.47, block 445 -->

2\. ue : injecte des erreurs multibits non corrigibles.

<!-- Source EN PDF p.47, block 446 -->

Pour déclencher l'erreur DDR ECC, utilisez le nœud suivant (le numéro que vous y répercutez détermine la quantité d'erreurs DDR ECC à déclencher) :

<!-- Source EN PDF p.47, block 447 -->

```text
echo 10 > /sys/module/rockchip_edac/parameters/rockchip_edac_trigger
```

<!-- Source EN PDF p.47, block 448 -->

Remarque :

<!-- Source EN PDF p.47, block 449 -->

1\. Si vous rencontrez le message d'erreur suivant, assurez-vous que EDIAC est activé dans le noyau et que le matériel supporte DDR ECC:

<!-- Source EN PDF p.47, block 450 -->

```text
echo 1 > /sys/module/rockchip_edac/parameters/rockchip_edac_trigger
sh: echo: write error: Operation not permitted
```

<!-- Source EN PDF p.47, block 451 -->

2\. Le comportement par défaut pour les erreurs non corrigées multibits (ue) est de redémarrer le système. Pour les erreurs corrigées en un seul bits (ce), la réponse par défaut du noyau est de enregistrer un avertissement et d'enregistrer le nombre d'erreurs dans le fichier /sys/devices/system/edac/mc/mc0/ce_count .

<!-- Source EN PDF p.47, block 452 -->

Pour injecter des erreurs de DDR ECC dans la HAL, veuillez vous référer à la section "Rockchip_Developer_Guide_HAL_DDR_ECC" dans la documentation.

<!-- Source EN PDF p.47, block 453 -->

### 1.27 Comment obtenir l'ID du fabricant DDR {#127-how-to-get-the-ddr-manufacturer-id}

<!-- Source EN PDF p.47, block 454 -->

Seuls les types LPDDR (tels que LPDDR2, LPDDR3, LPDDR4, LPDDR4X, LPDDR5, LPDDR5X) ont des ID du fabricant, alors que les types DDR (tels que DDR2, DDR3, DDR4) n'ont pas d'ID du fabricant.

<!-- Source EN PDF p.47, block 455 -->

#### 1.27.1 Nœud dmcdbg via le noyau {#1271-dmcdbg-node-through-kernel}

<!-- Source EN PDF p.47, block 456 -->

Les plates-formes suivantes prennent en charge l'obtention de l'ID du fabricant DDR via proc/dmcdbg/dmcinfo

<!-- Source EN PDF p.47, block 457 -->

RK3566

<!-- Source EN PDF p.47, block 458 -->

RK3568

<!-- Source EN PDF p.47, block 459 -->

RK3326

<!-- Source EN PDF p.47, block 460 -->

RK3326S

<!-- Source EN PDF p.47, block 461 -->

Vous devez d'abord activer le noeud dmcdbg sur la plateforme correspondante dtsi (si le nœud n'existe pas, cette plate-forme ne le supporte pas). Par exemple, RK356X, dans le fichier arch/arm64/boot/dts/rockchip/rk3568.dtsi, active le nœud dmcdbg :

<!-- Source EN PDF p.48, block 462 -->

```text
dmcdbg: dmcdbg {
    compatible = "rockchip,rk3568-dmcdbg";
    status = "okay";
};
```

<!-- Source EN PDF p.48, block 463 -->

Après la recompilation, mettez à jour le micrologiciel du noyau et démarrez-le. Vous pouvez obtenir l'ID du fabricant DDR et d'autres informations DDR via la commande cat proc/dmcdbg/dmcinfo .

<!-- Source EN PDF p.48, block 464 -->

```text
console:/ # cat proc/dmcdbg/dmcinfo
DramType: LPDDR4
Dram ID: MR5=0x1,MR6=0x0,MR7=0x1 /* The MR5 is the manufacturer ID, and MR6 and MR7
are the version IDs reserved for the manufacturer definition */
DramCapacity:
CS Count: 1
Bus Width: 32 bit
Column: 10
Bank: 8
CS0_Row: 16
CS1_Row: 0
DieBusWidth: 16 bit
TotalSize: 2048 MB
devfreq/dmc: Enable
governor: dmc_ondemand
cur_freq: 780000000
NOTE:
more information about dmc can get from /sys/class/devfreq/dmc.
```

<!-- Source EN PDF p.48, block 465 -->

#### 1.27.2 Informations de sortie via le chargeur {#1272-output-information-through-loader}

<!-- Source EN PDF p.48, block 466 -->

La sortie du chargeur RK3576/RK3588 contient l'ID du fabricant

<!-- Source EN PDF p.48, block 467 -->

```text
DDR ... v1.14
LPDDR5, 2736MHz
channel[0] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
Manufacturer ID:0xff /* This is the manufacturer ID */
...
change to F0: 2736MHz
out
```

<!-- Source EN PDF p.48, block 468 -->

La sortie de chargeuse RK3399 contient l'ID du fabricant

<!-- Source EN PDF p.49, block 469 -->

```text
DDR Version ...
In
channel 0
...
MR5=0xFF /* This is the manufacturer ID */
...
change freq to 416MHz 0,1
Channel 0: LPDDR4,416MHz
Bus Width=32 Col=10 Bank=8 Row=16 CS=1 Die Bus-Width=16 Size=2048MB
Channel 1: LPDDR4,416MHz
Bus Width=32 Col=10 Bank=8 Row=16 CS=1 Die Bus-Width=16 Size=2048MB
...
OUT
```

<!-- Source EN PDF p.49, block 470 -->

#### 1.27.3 Points à noter {#1273-points-to-note}

<!-- Source EN PDF p.49, block 471 -->

Il convient de noter les points suivants :

<!-- Source EN PDF p.49, block 472 -->

1\. Seuls les types LPDDR (tels que LPDDR2, LPDDR3, LPDDR4, LPDDR4X, LPDDR5, LPDDR5X) ont un ID du fabricant, un type DDR (tels que DDR2, DDR3, DDR4) n'a pas d'ID du fabricant.

<!-- Source EN PDF p.49, block 473 -->

2\. L'ID du fabricant indique le fabricant de la plaquette, et non les informations sur la marque DDR emballées. Parce que de nombreux fournisseurs de DDR n'ont pas la capacité de produire des plaquettes.

<!-- Source EN PDF p.49, block 474 -->

3\. Pour tous les LPDDR, le numéro de modèle sur l'impression de l'écran d'emballage ne peut pas être obtenu. Ceci est différent de Nand Flash ou eMMC.

<!-- Source EN PDF p.49, block 475 -->

4\. La résolution du fabricant de wafer ID suit JEP166 de la norme JEDEC.

<!-- Source EN PDF p.49, block 476 -->

#### 1.27.4 Tableau d'identification du fabricant {#1274-manufacturer-id-table}

<!-- Source EN PDF p.49, block 477 -->

Ce qui suit est le dernier tableau d’identification du fabricant à la fin de ce document.

<!-- Source EN PDF p.49, block 478 -->

Il y aura des mises à jour dans l'avenir. Vous pouvez rechercher JEP166 chez https://www.jedec.org pour trouver la dernière table d'identification du fabricant.

<!-- Source EN PDF p.49, block 479 -->

LPDDR2, LPDDR3 Tableau d'identification du fabricant:

<!-- Source EN PDF p.50, block 480 -->

| Valeur MR5 | Nom du fabricant |
|---|---|
| 0x1 | Samsung |
| 0x2 | Qimonda |
| 0x3 | Elpida |
| 0x4 | Étron |
| 0x5 | Nanya |
| 0x6 | SK hynix |
| 0x7 | Moselle |
| 0x8 | Winbond |
| 0x9 | ESMT |
| 0xa | Zentel |
| 0xb | Extension |
| 0xc | SST |
| 0xd | ZMOS |
| 0xe | Intel |
| 0x12 | Être Advanced Memory Corp |
| 0x1a | Xi'an UniIC Semiconductors Co., Ltd |
| 0x1b | ISSI |
| 0x1c | JSC |
| 0xaa | Tezzaron |
| 0xc2 | Macronix |
| 0xf8 | Fidélix |
| 0xfc | eveRAM |
| 0xfd | Mémoire AP |
| 0xfe | Numonyx |
| 0xff | Micron |

<!-- Source EN PDF p.50, block 481 -->

LPDDR4 Tableau d'identification du fabricant:

<!-- Source EN PDF p.51, block 482 -->

| Valeur MR5 | Nom du fabricant |
|---|---|
| 0x1 | Samsung |
| 0x5 | Nanya |
| 0x6 | SK hynix |
| 0x8 | Winbond |
| 0x9 | ESMT |
| 0x13 | CXMT |
| 0x1a | Xi'an UniIC Semiconductors Co., Ltd |
| 0x1c | JSC |
| 0xf8 | Fidélix |
| 0xf9 | Mémoire ultra |
| 0xfd | Mémoire AP |
| 0xff | Micron |

<!-- Source EN PDF p.51, block 483 -->

LPDDR5 Tableau d'identification du fabricant:

<!-- Source EN PDF p.51, block 484 -->

| Valeur MR5 | Nom du fabricant |
|---|---|
| 0x1 | Samsung |
| 0x5 | Nanya |
| 0x6 | SK hynix |
| 0x8 | Winbond |
| 0x9 | ESMT |
| 0x13 | CXMT |
| 0xe5 | Dosilicium |
| 0xff | Micron |

<!-- Source EN PDF p.52, block 485 -->

### 1.28 FAQ relatives aux signaux {#128-signal-related-faqs}

<!-- Source EN PDF p.52, block 486 -->

#### 1.28.1 tINIT3 ne satisfait pas au protocole {#1281-tinit3-does-not-satisfy-the-protocol}

<!-- Source EN PDF p.52, block 487 -->

Raison : Lorsque la plateforme Rockchip effectue l'initialisation DDR, le signal RESET réinitialise plusieurs fois. et le fabricant de mesure a utilisé par erreur le niveau élevé du premier signal RESET comme point de mesure de tINIT3, de sorte que le tINIT3 mesuré ne respecte pas le protocole.

<!-- Source EN PDF p.52, block 488 -->

Pour la méthode de mesure correcte, le dernier signal RESET de haut niveau doit être utilisé comme point de mesure de tINIT3. Comme indiqué ci-après,

<!-- Source EN PDF p.52, block 489 -->

M2 ne peut pas être utilisé comme point de mesure, mais M3 doit être utilisé comme point de mesure.

<!-- Source EN PDF p.52, block 490 -->

![Chiffre technique source — PDF 52](/docs/rockchip-ddr/assets/en-p52-figure1.webp)

<!-- Source EN PDF p.52, block 491 -->

#### 1.28.2 Remarque sur l'activation du DDR ODT {#1282-note-of-enable-ddr-odt}

<!-- Source EN PDF p.52, block 492 -->

Selon les normes JEDEC, LPDDR4/LPDDR4X ne supporte pas l'activation de ODT sous 800MHz.

<!-- Source EN PDF p.52, block 493 -->

Selon les normes JEDEC, DDR4 ne supporte pas l'activation de ODT sous 625MHz.

<!-- Source EN PDF p.53, block 494 -->

### 1.29 Problème de taux de rafraîchissement à haute température {#129-high-temperature-refresh-rate-problem}

<!-- Source EN PDF p.53, block 495 -->

Lorsque la température est supérieure à 85°C, le DDR doit être rafraîchi deux fois.

<!-- Source EN PDF p.53, block 496 -->

Cette exigence nécessite une attention particulière pour les produits standards industriels et automobiles.

<!-- Source EN PDF p.53, block 497 -->

La plate-forme Rockchip dispose des méthodes suivantes pour doubler le taux de rafraîchissement :

<!-- Source EN PDF p.53, block 498 -->

LPDDR4, LPDDR4X, LPDDR5 et LPDDR5X ont leurs propres capteurs de température, qui peuvent indiquer le taux de rafraîchissement requis par MR4 en fonction de la température. Certaines plateformes Rockchip implémentent un ensemble de fonctions de détartrage automatique de température, appelé dératisation. Le taux de rafraîchissement peut être automatiquement ajusté en fonction des informations MR4 fournies par la matrice DDR. Cela permet de rafraîchissement et de correspondance de température.

<!-- Source EN PDF p.53, block 499 -->

LPDDR3 ne supporte pas la fonction de dératisation pour certaines raisons matérielles et un double taux de rafraîchissement forcé.

<!-- Source EN PDF p.53, block 500 -->

Pour DDR3 et DDR4, puisqu'ils n'ont pas de capteur de température et n'ont pas la fonction de MR4 pour indiquer le taux de rafraîchissement requis, le dérapage ne peut être utilisé. Ce type de décevoir nécessite un double taux de rafraîchissement forcé.

<!-- Source EN PDF p.53, block 501 -->

Les clients peuvent modifier le ext_temp_ref du bac DDR pour doubler le taux de rafraîchissement

<!-- Source EN PDF p.53, block 502 -->

![Chiffre technique source — PDF 53](/docs/rockchip-ddr/assets/en-p53-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| Paramètre | Valeur | Plage valide | Unité | Descriptif |
|---|---|---|---|---|
| ext_temp_ref | 0 |  | — | 0 : décision de code (1x pour une puce normale, 2x pour 3568M/3568J) ; 1 : correction du rafraîchissement 2x ; 2 : correction du rafraîchissement 4x ; 3 : correction de l'actualisation 1x |

<!-- Source EN PDF p.53, block 503 -->

Pour la méthode de modification, voir le chapitre « Modifier le fichier bin DDR » pour plus de détails

<!-- Source EN PDF p.53, block 504 -->

Remarque : les puces industrielles, les puces automobiles et les puces à large température de Rockchip ont toutes des taux de rafraîchissement modifiés, et il n'est pas nécessaire de les doubler vous-même via cet outil.

<!-- Source EN PDF p.53, block 505 -->

Dans l'outil, la relation correspondante entre le rafraîchissement fixe 2x/4x/1x est la suivante

<!-- Source EN PDF p.53, block 506 -->

| ext_temp_ref | DDR2/DDR3/DDR4 | LPDDR3/LPDDR4/LPDDR4x/LPDDR5 |
|---|---|---|
| Correction d'un rafraîchissement 1x | tREFI=7.8us | tREFI=3.9us |
| Correction du rafraîchissement 2x | tREFI=3.9us | tREFI=1.95us |
| Correction du rafraîchissement 4x | tREFI=1.95us | tREFI=0.975us |

<!-- Source EN PDF p.53, block 507 -->

Pour les plates-formes conventionnelles qui ne sont pas des puces industrielles, des puces automobiles et des puces à large température, un taux de rafraîchissement de 1x est utilisé par défaut, sauf pour la DRAM avec la fonction de déclassement activée.

<!-- Source EN PDF p.53, block 508 -->

Les méthodes actuelles de traitement des puces industrielles, des puces automobiles et des puces à large température de Rockchip ainsi que les exigences de version du bac DDR sont les suivantes :

<!-- Source EN PDF p.54, block 509 -->

| Plateforme | Type DDR | Méthodes de traitement et exigences de version du bac DDR |
|---|---|---|
| RK3308J/M RK3308K RK3308GK | Tous les types de DDR | Utilisez rk3308_ddr_XXXMHz_uartX_mX_v1.26.bin et les versions ultérieures par défaut est 4x rafraîchissement (i.e. 0,25x tREFI) |
| RK3568J/M | LPDDR3 DDR3 DDR4 | Utiliser rk3568_ddr_XXXXMHz_v1.16.bin et les versions ultérieures par défaut est 2x rafraîchissement (i.e. 0.5x tREFI) |
| RK3568J/M | LPDDR4 LPDDR4X | Utiliser rk3568_ddr_XXXXMHz_v1.18.bin et versions ultérieures Activer la fonction de dératisation par défaut |
| RK3588J/M | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | Utiliser rk3588_ddr_XXXXMHz_v1.13.bin et versions ultérieures Activer la fonction de dératisation par défaut |
| RV1126K | Tous les types de DDR | Utiliser rv1126_ddr_XXXXMHz_v1.03.bin et les versions ultérieures par défaut est 2x rafraîchissement (i.e. 0.5x tREFI) |

<!-- Source EN PDF p.54, block 510 -->

Les plates-formes avec bac DDR par défaut ont la fonction de déclassement activée, comme suit

<!-- Source EN PDF p.54, block 511 -->

| Plateforme | Type DDR | Méthodes de traitement et exigences de version du bac DDR |
|---|---|---|
| RK3528 | LPDDR4 LPDDR4X | Utiliser rk3528_ddr_XXXXMHz_v1.07.bin ou rk3528_ddr_XXXXMHz_2L_PCB_v1.07.bin ou rk3528_ddr_XXXXMHz_4BIT_PCB_v1.07.bin` et versions ultérieures Activer la fonction de dératisation par défaut |
| RK3562 | LPDDR4 LPDDR4X | Utiliser rk3562_ddr_XXXXMHz_v1.05.bin orrk3562_ddr_XXXXMHz_ultra_v1.05.bin et versions ultérieures Activer la fonction de détartrage par défaut |
| RK3568 | LPDDR4 LPDDR4X | Utiliser rk3568_ddr_XXXXMHz_v1.18.bin et versions ultérieures Activer la fonction de dératisation par défaut |
| RK3576 | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | Utiliser rk3576_ddr_XXXXMHz_v1.00.bin et versions ultérieures Activer la fonction de dératisation par défaut |
| RK3588 | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | Utiliser rk3588_ddr_XXXXMHz_v1.13.bin et versions ultérieures Activer la fonction de dératisation par défaut |

<!-- Source EN PDF p.55, block 512 -->

## 2. Chapitre 2 Guide de dépannage du DDR {#2-chapter-2-ddr-troubleshooting-guide}

<!-- Source EN PDF p.55, block 513 -->

### 2.1 Comment confirmer s'il s'agit d'un problème DDR {#21-how-to-confirm-whether-it-is-a-ddr-problem}

<!-- Source EN PDF p.55, block 514 -->

1\. Afficher le journal UART

<!-- Source EN PDF p.55, block 515 -->

1\. Si le journal UART signale une erreur dans la partie d'initialisation DDR du chargeur, il doit s'agir d'un problème DDR.

<!-- Source EN PDF p.55, block 516 -->

2\. Vérifiez si les informations sur la ligne, la colonne, la banque, le type de DRAM et la largeur du bus de la capacité DDR dans le journal de la partie d'initialisation DDR dans le chargeur sont correctes. Si les informations sont erronées, cela peut entraîner des problèmes DDR.

<!-- Source EN PDF p.55, block 517 -->

3\. Si le journal UART indique une panique dans le système, vous pouvez essayer plusieurs fois pour voir si les adresses de panique sont cohérentes. S’ils sont cohérents, il ne s’agit fondamentalement pas d’un problème de DDR. S'ils sont incohérents, il peut s'agir d'un problème DDR ou d'un problème d'intégrité de l'alimentation.

<!-- Source EN PDF p.55, block 518 -->

2\. Vérifiez si l'affichage est normal. Si l'affichage est anormal, il s'agit probablement d'un problème DDR.

<!-- Source EN PDF p.55, block 519 -->

3\. Effectuer un test de dépistage :

<!-- Source EN PDF p.55, block 520 -->

1\. Réduisez la fréquence du GPU ARM et augmentez la tension de manière appropriée à la fréquence fixe. Si cela fonctionne, ce n'est pas un problème DDR. En gros, on peut confirmer qu'il s'agit d'un problème d'alimentation électrique.

<!-- Source EN PDF p.55, block 521 -->

2\. Désactivez la fonction DDR Frequency Scaling. Si cela fonctionne, le problème est probablement dû à la mise à l'échelle de la fréquence DDR.

<!-- Source EN PDF p.55, block 522 -->

3\. Réduisez la fréquence DDR à une fréquence sûre (telle que 324 M). Si cela fonctionne, il y a une forte probabilité qu'il y ait un problème avec la qualité du signal DDR.

<!-- Source EN PDF p.55, block 523 -->

### 2.2 Plusieurs causes principales des problèmes de DDR {#22-several-main-causes-of-ddr-problems}

<!-- Source EN PDF p.55, block 524 -->

1\. Problème d'alimentation électrique:

<!-- Source EN PDF p.55, block 525 -->

1\. Les condensateurs sur le schéma ne suffisent pas, les condensateurs sont placés trop loin de la puce et la répartition des condensateurs est déraisonnable.

<!-- Source EN PDF p.55, block 526 -->

2\. La boucle de rétroaction de puissance n'est pas ramenée vers l'extrémité PMU/DC-DC depuis l'extrémité comme requis.

<!-- Source EN PDF p.55, block 527 -->

3\. Vérifiez si le cuivre est traité selon les règles de disposition RK.

<!-- Source EN PDF p.55, block 528 -->

4\. Le GND directement sous la puce emballée LQFP doit être étamé pour assurer une bonne mise à la terre, sinon cela affectera la qualité de l'alimentation interne de la puce et la dissipation thermique.

<!-- Source EN PDF p.55, block 529 -->

2\. Questions relatives à l'intégrité des signaux:

<!-- Source EN PDF p.55, block 530 -->

1\. Traces de longueur inégale sur le PCB. Certaines plates-formes RK ne disposent pas de diverses formations en lecture/écriture, et des traces de longueur inégale sacrifieront directement le temps de configuration/de maintien du DDR.

<!-- Source EN PDF p.55, block 531 -->

2\. Espacement des lignes trop étroit. Un espacement des lignes trop étroit entraînera de graves problèmes de diaphonie.

<!-- Source EN PDF p.55, block 532 -->

3\. Les branches de la topologie de type T sont de longueur inégale. Les branches de longueur inégale

<!-- Source EN PDF p.56, block 533 -->

détériorer le bord du signal et rendre le bord non monotone.

<!-- Source EN PDF p.56, block 534 -->

4\. Incomplétude de la boucle de la couche de référence du signal. Lorsque le cuivre est appliqué, l'espace est trop grand, ce qui entraîne la coupure directe de la couche de référence par le via, ce qui entraînera des problèmes d'intégrité du signal.

<!-- Source EN PDF p.56, block 535 -->

3\. Défaut de l'élément DRAM:

<!-- Source EN PDF p.56, block 536 -->

1\. Certaines marques blanches, étant donné qu'elles n'ont pas été testées et que certaines peuvent même être éliminées par l'usine, le rendement ne peut être garanti.

<!-- Source EN PDF p.56, block 537 -->

2\. Certaines marques blanches peuvent avoir une faible impédance de pilote.

<!-- Source EN PDF p.56, block 538 -->

3\. Hynix 4Gb C die DDR3, tel que H5TQ4G63CFR , noyau 3.10 code précoce doit être patché avant qu'il puisse être utilisé.

<!-- Source EN PDF p.56, block 539 -->

### 2.3 Quelques méthodes pour résoudre les problèmes DDR {#23-some-methods-to-solve-ddr-problems}

<!-- Source EN PDF p.56, block 540 -->

La manière générale de résoudre les problèmes de DDR est de trouver un modèle et d'essayer de trouver le modèle de gel, comme le gel à une certaine fréquence, si le gel après le réveil est lié au temps de sommeil, etc. Essayez diverses méthodes telles que la fréquence fixe, l'essai de différentes fréquences, l'augmentation de la tension, la modification de la force du lecteur, etc. pour vérifier les possibilités une par une et affiner la portée du problème.

<!-- Source EN PDF p.56, block 541 -->

1\. Journaux d'erreur pendant l'initialisation du DDR

<!-- Source EN PDF p.56, block 542 -->

1\. "rd addr 0x... = 0x...", "Erreur 16 bits !!!", "périphérique inconnu", il s'agit essentiellement d'un problème de soudure. Les problèmes de soudure peuvent être vérifiés avec le « Rockchip Platform DDR Test Tool » pour trouver directement le problème.

<!-- Source EN PDF p.56, block 543 -->

2\. Pour certaines capacités de DRAM n'est pas une puissance de 2, comme 768MB,1.5GB,3GB et d'autres DRAM spéciales, certaines versions du code peuvent ne pas être compatibles. Vous pouvez mettre à jour vers le dernier chargeur. S'il y a encore des anomalies, vous pouvez contacter les ingénieurs DDR pour analyse.

<!-- Source EN PDF p.56, block 544 -->

3\. Pour l'erreur signalée dans le chargeur DDR, la plupart sont des problèmes de soudure. Vous pouvez essayer d'utiliser l'option spéciale de soudure de l'outil de test DDR pour sélectionner les éléments de test de capacité correspondante pour l'analyse des tests.

<!-- Source EN PDF p.56, block 545 -->

2\. Vérifiez si les informations sur la ligne, la colonne, la banque, la largeur de bits et le type de DRAM de la capacité DDR dans le journal de la partie d'initialisation DDR du chargeur sont correctes.

<!-- Source EN PDF p.56, block 546 -->

Comme le montre la figure ci-dessous, la première ligne est la version du code DDR, la troisième ligne est la fréquence DDR, la quatrième ligne est le type DDR et la cinquième ligne de gauche à droite est la largeur du bus DRAM, le numéro de colonne, le numéro de banque, le numéro de ligne, le numéro de sélection de puce, la largeur du bus de puce et la capacité totale. Une fois que la septième ligne "OUT" s'est affichée, indiquant que l'initialisation DDR est réussie et se termine, ce qui suit est le journal imprimé par usbplug ou miniloader. Si la largeur du bus de matrice est plus grande que la largeur réelle, il n'y aura pas de problème, mais si elle est plus petite que la largeur réelle, cela provoquera un crash.

<!-- Source EN PDF p.56, block 547 -->

![Chiffre technique source — PDF 56](/docs/rockchip-ddr/assets/en-p56-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

```text
DDR Version V1.06 20171026
In
300MHz
DDR3
Bus Width=32 Col=10 Bank=8 Row=15 CS=2 Die Bus-Width=16 Size=2048MB
mach:14
OUT
Boot1 Release Time: 2017-06-12, version: 2.37
```

<!-- Source EN PDF p.56, block 548 -->

3\. Vérifiez si l'affichage est normal.

<!-- Source EN PDF p.56, block 549 -->

Lorsque le système tombe en panne, même si le processeur s'arrête, le vop récupère toujours les données du DDR à plusieurs reprises.

<!-- Source EN PDF p.57, block 550 -->

et affichez-le à l'écran. Par conséquent, lorsque le système tombe en panne, vous pouvez observer directement l'écran pour déterminer de manière préliminaire l'état du DDR à ce moment-là.

<!-- Source EN PDF p.57, block 551 -->

1\. Si l'affichage est normal, cela signifie que le DDR est accessible normalement, mais cela ne signifie pas que l'exception n'est pas causée par le DDR.

<!-- Source EN PDF p.57, block 552 -->

2\. Si l'affichage est anormal.

<!-- Source EN PDF p.57, block 553 -->

Comme le montre la figure ci-dessous, il se peut que le processus de changement de fréquence DDR plante et rende la DDR inaccessible. À ce stade, vous pouvez essayer de corriger la fréquence. Ou il peut s'agir d'un problème d'alimentation électrique qui provoque une anomalie logique du contrôleur DDR.

<!-- Source EN PDF p.57, block 554 -->

![Chiffre technique source — PDF 57](/docs/rockchip-ddr/assets/en-p57-figure1.webp)

<!-- Source EN PDF p.57, block 555 -->

Comme le montre la figure ci-dessous. Les défauts de configuration des PCB causent des problèmes d'intégrité de la puissance et de signal qui font déverrouiller la DLL DDR3. Vous pouvez essayer d'augmenter la valeur de VCC_DDR à 1.6V ou de contourner dll pour résoudre le problème.

<!-- Source EN PDF p.58, block 556 -->

![Chiffre technique source — PDF 58](/docs/rockchip-ddr/assets/en-p58-figure1.webp)

<!-- Source EN PDF p.58, block 557 -->

4\. Vérifiez si c'est un problème d'alimentation

<!-- Source EN PDF p.58, block 558 -->

1\. Fixez le CPU/GPU à une fréquence inférieure et augmentez la tension arm/logique. S'il y a une amélioration, il s'agit peut-être d'un problème d'alimentation.

<!-- Source EN PDF p.58, block 559 -->

2\. Examinez la disposition pour voir s'il y a des problèmes avec l'alimentation électrique.

<!-- Source EN PDF p.58, block 560 -->

3\. Mesurez l’ondulation de l’alimentation.

<!-- Source EN PDF p.58, block 561 -->

5\. Vérifier s'il y a un problème d'intégrité du signal

<!-- Source EN PDF p.58, block 562 -->

1\. Réduisez la fréquence DDR. S'il y a une amélioration, il s'agit probablement d'un problème d'intégrité du signal.

<!-- Source EN PDF p.58, block 563 -->

2\. examinez la mise en page et les fichiers Gerber pour vérifier si le routage est raisonnable et si la couche de référence est complète.

<!-- Source EN PDF p.58, block 564 -->

3\. Augmentez ou diminuez de manière appropriée la force d'entraînement/ODT pour voir s'il y a une amélioration.

<!-- Source EN PDF p.58, block 565 -->

4\. Modifiez la valeur de résistance de RZQ pour voir s'il y a une amélioration. Nous avons rencontré des lpddr3 220ball qui nécessitent que RZQ soit réduit ou supprimé pour améliorer la force d'entraînement.

<!-- Source EN PDF p.58, block 566 -->

6\. Marque blanche

<!-- Source EN PDF p.58, block 567 -->

Si vous avez vérifié l'intégrité de l'alimentation, l'intégrité du signal, etc. et qu'il n'y a aucun problème, vous pouvez seulement soupçonner qu'il peut y avoir un problème avec l'unité de stockage DRAM. Vous pouvez essayer les méthodes suivantes pour résoudre le problème.

<!-- Source EN PDF p.58, block 568 -->

1\. Éteignez pd_idle et sr_idle pour voir si cela fonctionne.

<!-- Source EN PDF p.58, block 569 -->

2\. Permutation DRAM DLL pour DDR3.

<!-- Source EN PDF p.58, block 570 -->

3\. Certains problèmes de cellules mémoire peuvent être détectés par les outils de test DDR. Il convient de noter que l’outil de test DDR n’est utilisé que comme outil auxiliaire. La réussite de l'outil de test ne signifie pas qu'il n'y a pas de problème de DRAM ou de stabilité de la carte.

<!-- Source EN PDF p.59, block 571 -->

## 3. Chapitre 3 Processus de vérification du DDR {#3-chapter-3-ddr-verification-process}

<!-- Source EN PDF p.59, block 572 -->

NOTE

<!-- Source EN PDF p.59, block 573 -->

1\. Pour Linux 4.19, Linux 5.10, Linux 6.1 et les versions ultérieures du noyau, Android OS, veuillez vous référer à la section « Processus de vérification DDR du système d'exploitation Android » ; tels que Buildroot, Yocto et Debian OS, veuillez vous référer à la section "Processus de vérification DDR du système d'exploitation Linux".

<!-- Source EN PDF p.59, block 574 -->

2\. Pour la version du noyau Linux 3.10, veuillez vous référer à la section « Processus de vérification Linux 3.10 DDR ».

<!-- Source EN PDF p.59, block 575 -->

3\. Le processus de vérification DDR de RV1108 et RK3308 est différent des autres plateformes. Veuillez consulter les sections « Processus de vérification DDR RV1108 » et « Processus de vérification DDR RK3308 » dans ce document pour plus de détails.

<!-- Source EN PDF p.59, block 576 -->

4\. Les fichiers de test décrits dans ce document sont requis pour le processus de vérification. Ce document leur est remis.

<!-- Source EN PDF p.59, block 577 -->

### 3.1 Processus de vérification DDR du système d'exploitation Android {#31-android-os-ddr-verification-process}

<!-- Source EN PDF p.59, block 578 -->

#### 3.1.1 Micrologiciel de test de compilation du système d'exploitation Android {#311-android-os-compile-test-firmware}

<!-- Source EN PDF p.59, block 579 -->

Tout d’abord, nous devons activer la fonction de mise à l’échelle de la fréquence DDR. Ouvrez le fichier DTS au niveau de la carte de la machine de test, recherchez les nœuds dfi et dmc et configurez status = "okay" .

<!-- Source EN PDF p.59, block 580 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    status = "okay";
    ...
};
```

<!-- Source EN PDF p.59, block 581 -->

Voici une brève introduction pour le firmware de mise à l'échelle de fréquence DDR. Si vous en avez besoin, veuillez consulter la section « Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau » dans « Rockchip_Developer_Guide_DDR_EN » pour plus de détails.

<!-- Source EN PDF p.59, block 582 -->

#### 3.1.2 Environnement de test de configuration du système d'exploitation Android {#312-android-os-set-up-test-environment}

<!-- Source EN PDF p.59, block 583 -->

##### 3.1.2.1 Téléchargement du micrologiciel {#3121-firmware-download}

<!-- Source EN PDF p.59, block 584 -->

Avant le test, vous devez connaître les informations suivantes :

<!-- Source EN PDF p.59, block 585 -->

1\. Système d'exploitation 32 bits ou système d'exploitation 64 bits

<!-- Source EN PDF p.60, block 586 -->

2\. La capacité DDR totale de la machine de test. (512MB ou 1GB ou 2GB...)

<!-- Source EN PDF p.60, block 587 -->

3\. Pour le test à fréquence fixe, le DDR doit exécuter la fréquence maximale. (533MHz ou 1560MHz ou 2112MHz ...)

<!-- Source EN PDF p.60, block 588 -->

##### 3.1.2.2 Configuration automatique de l'environnement {#3122-automatically-set-up-environment}

<!-- Source EN PDF p.60, block 589 -->

1\. Entrez le répertoire "android_ddr_test_files" du fichier de test DDR, double-cliquez sur le fichier push_files.bat, sélectionnez et entrez 1 ou 2 selon les conseils de script et le type de firmware. Ensuite, attendez que l'environnement de test se complète automatiquement.

<!-- Source EN PDF p.60, block 590 -->

Remarque : Après avoir exécuté le script, vous devez vérifier si tout est exécuté normalement et confirmer s'il y a un message d'erreur via le journal imprimé.

<!-- Source EN PDF p.60, block 591 -->

2\. S'il n'y a pas d'exception pour la configuration automatique, vous pouvez ignorer la section « Configuration manuelle de l'environnement de test ».

<!-- Source EN PDF p.60, block 592 -->

##### 3.1.2.3 Configuration manuelle de l'environnement {#3123-manually-set-up-environment}

<!-- Source EN PDF p.60, block 593 -->

Si la configuration de l'environnement de test a automatiquement échoué, vous pouvez le faire manuellement. Veuillez sélectionner et installer les fichiers suivants dans le répertoire "android_ddr_test_files".

<!-- Source EN PDF p.60, block 594 -->

1\. Installez FishingJoy.

<!-- Source EN PDF p.60, block 595 -->

Remarque : fishjoy est un APK tiers. Veuillez l'obtenir par vous-même. Vous pouvez également choisir d’autres APK pouvant s’exécuter automatiquement pendant la période de test ou lire des vidéos en boucle.

<!-- Source EN PDF p.60, block 596 -->

```text
<adb_tool> adb.exe install fishingjoy1.apk
```

<!-- Source EN PDF p.60, block 597 -->

2\. Poussez le test d'application de stress.

<!-- Source EN PDF p.60, block 598 -->

Selon le firmware de la machine d'essai étant soit linux 64bit ou linux 32bit, sélectionnez la version correspondante de stressapptest dans le répertoire "static_stressapptest" pour pousser.

<!-- Source EN PDF p.60, block 599 -->

Par exemple :

<!-- Source EN PDF p.60, block 600 -->

Si le firmware de test est Linux 32bit, sélectionnez stressapptest_32bit pour pousser.

<!-- Source EN PDF p.60, block 601 -->

```text
<adb_tool> adb.exe push stressapptest_32bit /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.60, block 602 -->

Si le firmware de test est Linux 64bit, sélectionnez stressapptest_64bit pour pousser.

<!-- Source EN PDF p.60, block 603 -->

```text
<adb_tool> adb.exe push stressapptest_64bit /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.60, block 604 -->

3\. Poussez le testeur de mémoire.

<!-- Source EN PDF p.60, block 605 -->

Selon le firmware de la machine d'essai étant soit linux 64bit ou linux 32bit, sélectionnez la version correspondante du memtester dans le répertoire "static_memtester" pour pousser.

<!-- Source EN PDF p.61, block 606 -->

Par exemple :

<!-- Source EN PDF p.61, block 607 -->

Si le firmware de test est Linux 32bit, sélectionnez memtester_32bit pour pousser.

<!-- Source EN PDF p.61, block 608 -->

```text
<adb_tool> adb.exe push memtester_32bit /data/memtester
<adb_tool> adb.exe shell chmod 0777 /data/memtester
```

<!-- Source EN PDF p.61, block 609 -->

Si le firmware de test est Linux 64bit, sélectionnez memtester_64bit pour pousser.

<!-- Source EN PDF p.61, block 610 -->

```text
<adb_tool> adb.exe push memtester_64bit /data/memtester
<adb_tool> adb.exe shell chmod 0777 /data/memtester
```

<!-- Source EN PDF p.61, block 611 -->

4\. Appuyez sur ddr_freq_scan.sh.

<!-- Source EN PDF p.61, block 612 -->

```text
<adb_tool> adb.exe push ddr_freq_scan.sh /data/ddr_freq_scan.sh
<adb_tool> adb.exe shell chmod 0777 /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.61, block 613 -->

5\. Écrivez les données du tampon du système de fichiers en mémoire sur le disque.

<!-- Source EN PDF p.61, block 614 -->

```text
<adb_tool> adb.exe shell sync
```

<!-- Source EN PDF p.61, block 615 -->

##### 3.1.2.4 Configurer l'environnement de test via le disque U et le port série {#3124-set-up-test-environment-through-u-disk-and-serial-port}

<!-- Source EN PDF p.61, block 616 -->

Si l'ADB ne peut pas être connecté, les fichiers nécessaires au processus de test peuvent être copiés sur la carte de test via le disque U. Et puis l'environnement de test peut être construit via le port série.

<!-- Source EN PDF p.61, block 617 -->

1\. Travaux préparatoires.

<!-- Source EN PDF p.61, block 618 -->

Une fois la machine allumée, ajoutez wake_lock pour empêcher la machine d'entrer dans le système suspendu par écho 1 > /sys/power/wake_lock , ou la machine de réglage par Setting->Dsiplay->Sleep->Ne jamais dormir pour rester éveillé.

<!-- Source EN PDF p.61, block 619 -->

Le disque U est connecté à l'ordinateur, puis copiez "android_ddr_test_files" sur le disque U.

<!-- Source EN PDF p.61, block 620 -->

Basculez vers l’utilisateur root pour obtenir les autorisations.

<!-- Source EN PDF p.61, block 621 -->

```text
<rk3399:/ $> su
```

<!-- Source EN PDF p.61, block 622 -->

Le disque U est connecté à la carte de test, puis copié les fichiers sous le répertoire "android_ddr_test_files", "static_memtester" et "static_stressapptest" dans le répertoire machine /data. Le disque U est généralement chargé dans le répertoire /mnt/media_rw/\*\*\* (\*\*\* : le nom de nœud de chaque disque U est différent, veuillez utiliser la touche TAB pour remplir le reste).

<!-- Source EN PDF p.61, block 623 -->

Par exemple :

<!-- Source EN PDF p.61, block 624 -->

Si le point de montage du lecteur USB est /mnt/media_rw/B4FE-5315 , exécutez la commande suivante :

<!-- Source EN PDF p.61, block 625 -->

```text
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/android_ddr_test_files /data/
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/static_memtester /data/
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/static_stressapptest /data/
```

<!-- Source EN PDF p.62, block 626 -->

2\. Configurer automatiquement l'environnement de test.

<!-- Source EN PDF p.62, block 627 -->

Si le firmware de la machine de test est Linux 32 bits, sélectionnez le script test_files_install_32bit.sh correspondant.

<!-- Source EN PDF p.62, block 628 -->

```text
<rk3399:/ #> chmod 0777 /data/android_ddr_test_files/test_files_install_32bit.sh
<rk3399:/ #> /data/android_ddr_test_files/test_files_install_32bit.sh
```

<!-- Source EN PDF p.62, block 629 -->

Si le firmware de la machine de test est Linux 64 bits, sélectionnez le script test_files_install_64bit.sh correspondant.

<!-- Source EN PDF p.62, block 630 -->

```text
<rk3399:/ #> chmod 0777 /data/android_ddr_test_files/test_files_install_64bit.sh
<rk3399:/ #> /data/android_ddr_test_files/test_files_install_64bit.sh
```

<!-- Source EN PDF p.62, block 631 -->

Il est nécessaire de vérifier si chaque élément a été exécuté normalement via les journaux imprimés. S'il n'y a pas d'exception pour la configuration automatique, vous pouvez ignorer la section « Configuration manuelle de l'environnement de test ».

<!-- Source EN PDF p.62, block 632 -->

3\. Configurer manuellement l'environnement de test.

<!-- Source EN PDF p.62, block 633 -->

Si la configuration de l'environnement de test échoue automatiquement, vous pouvez le faire manuellement.

<!-- Source EN PDF p.62, block 634 -->

Si le firmware de la machine de test est Linux 32 bits, copiez les fichiers correspondants requis pour le test.

<!-- Source EN PDF p.62, block 635 -->

```text
<rk3399:/ #> cp /data/static_stressapptest/stressapptest_32bit /data/stressapptest
<rk3399:/ #> cp /data/static_memtester/memtester_32bit /data/memtester
<rk3399:/ #> cp /data/android_ddr_test_files/ddr_freq_scan.sh /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 636 -->

Si le firmware de la machine de test est Linux 64 bits, copiez les fichiers correspondants requis pour le test.

<!-- Source EN PDF p.62, block 637 -->

```text
<rk3399:/ #> cp /data/static_stressapptest/stressapptest_64bit /data/stressapptest
<rk3399:/ #> cp /data/static_memtester/memtester_64bit /data/memtester
<rk3399:/ #> cp /data/android_ddr_test_files/ddr_freq_scan.sh /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 638 -->

Modifier l'autorisation du fichier.

<!-- Source EN PDF p.62, block 639 -->

```text
<rk3399:/ #> chmod 777 /data/memtester /data/stressapptest /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 640 -->

Installez FishingJoy.

<!-- Source EN PDF p.62, block 641 -->

Remarque : fishjoy est un APK tiers. Veuillez l'obtenir par vous-même. Vous pouvez également choisir d’autres APK pouvant s’exécuter automatiquement pendant la période de test ou lire des vidéos en boucle.

<!-- Source EN PDF p.62, block 642 -->

```text
<rk3399:/ #> pm install /data/fishingjoy1.apk
```

<!-- Source EN PDF p.62, block 643 -->

Écrivez les données du tampon du système de fichiers en mémoire sur le disque.

<!-- Source EN PDF p.62, block 644 -->

```text
<rk3399:/ #> sync
```

<!-- Source EN PDF p.63, block 645 -->

#### 3.1.3 Système d'exploitation Android Vérifier la capacité DDR {#313-android-os-verify-ddr-capacity}

<!-- Source EN PDF p.63, block 646 -->

Vérifiez si la capacité MemTotal correspond à la capacité réelle de la machine d'essai par `<rkxxxx:/ #>` cat /proc/meminfo .

<!-- Source EN PDF p.63, block 647 -->

journal par exemple :

<!-- Source EN PDF p.63, block 648 -->

```text
rkxxxx:/ # cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.63, block 649 -->

512MB est approximativement égal à 533504 Ko

<!-- Source EN PDF p.63, block 650 -->

1GB est approximativement égal à 1048576 Ko

<!-- Source EN PDF p.63, block 651 -->

1.5GB est approximativement égal à 1582080 Ko

<!-- Source EN PDF p.63, block 652 -->

2GB est approximativement égal à 2097152 Ko

<!-- Source EN PDF p.63, block 653 -->

3GB est approximativement égal à 3145728 Ko

<!-- Source EN PDF p.63, block 654 -->

4GB est approximativement égal à 4194304 Ko

<!-- Source EN PDF p.63, block 655 -->

En raison de la différence dans la gestion de l'allocation de mémoire système, un léger écart est normal.

<!-- Source EN PDF p.63, block 656 -->

#### 3.1.4 Test de fréquence DDR de correction du système d'exploitation Android {#314-android-os-fix-ddr-frequency-test}

<!-- Source EN PDF p.63, block 657 -->

1\. Ouvrez la pêche.

<!-- Source EN PDF p.63, block 658 -->

2\. Basculez vers l’utilisateur root pour obtenir les autorisations.

<!-- Source EN PDF p.63, block 659 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.63, block 660 -->

3\. Correction de la fréquence DDR.

<!-- Source EN PDF p.63, block 661 -->

Veuillez définir la fréquence DDR maximale prise en charge par la machine de test.

<!-- Source EN PDF p.63, block 662 -->

Par exemple :

<!-- Source EN PDF p.63, block 663 -->

Si besoin, exécutez 2112MHz.

<!-- Source EN PDF p.63, block 664 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 2112000000
```

<!-- Source EN PDF p.63, block 665 -->

Si besoin, exécutez 1056MHz.

<!-- Source EN PDF p.63, block 666 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 1056000000
```

<!-- Source EN PDF p.63, block 667 -->

Si besoin, exécutez 600MHz.

<!-- Source EN PDF p.63, block 668 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 600000000
```

<!-- Source EN PDF p.63, block 669 -->

4\. Vérifiez que la fréquence est correcte par journal.

<!-- Source EN PDF p.64, block 670 -->

journal par exemple :

<!-- Source EN PDF p.64, block 671 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 1560000000
already change to 1560000000 done.
change frequency to available max frequency done.
```

<!-- Source EN PDF p.64, block 672 -->

5\. Obtenez la taille de l’espace mémoire libre disponible pour les tests DDR.

<!-- Source EN PDF p.64, block 673 -->

Utilisez la commande free -m pour vérifier l'utilisation de la mémoire système. Généralement, 90 % de la mémoire disponible pour le lancement de nouvelles applications (c'est-à-dire la valeur « disponible ») est utilisée pour les tests DDR.

<!-- Source EN PDF p.64, block 674 -->

journal par exemple :

<!-- Source EN PDF p.64, block 675 -->

```text
<rkxxxx:/ #> free -m
               total used free shared buff/cache available
Mem: 3909 433 3294 9 181 3427
Swap: 0 0 0
```

<!-- Source EN PDF p.64, block 676 -->

Si la quantité actuelle de mémoire disponible pour le lancement de nouvelles applications (c'est-à-dire la valeur « disponible ») est 3427MB, la taille de l'espace mémoire sélectionné pour les tests DDR est 3427MB \* 0,9 = 3084MB.

> Comparaison des sources : le paragraphe chinois correspondant indique 3427MB disponible mais calcule 3294MB*0,9=3084MB. Cette source anglaise utilise 3427MB*0.9 ; l'écart est enregistré plutôt que réconcilié en silence.

<!-- Source EN PDF p.64, block 677 -->

6\. Exécutez le programme stressapptest, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.64, block 678 -->

Exécuter le programme stressapptest

<!-- Source EN PDF p.64, block 679 -->

Descriptions des paramètres clés pour stressapptest :

<!-- Source EN PDF p.64, block 680 -->

-M Mo octets : spécifiez la taille de l'espace mémoire à allouer pour les tests, en Mo.

<!-- Source EN PDF p.64, block 681 -->

-s secondes : Spécifiez la durée du test en secondes. Pour un test de 12 heures, utilisez 43 200 secondes.

<!-- Source EN PDF p.64, block 682 -->

Par exemple :

<!-- Source EN PDF p.64, block 683 -->

Si l'espace mémoire disponible pour stressapptest est 3084MB et que vous souhaitez exécuter le test pendant 12 heures (43 200 secondes), exécutez la commande suivante :

<!-- Source EN PDF p.64, block 684 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 3084
```

<!-- Source EN PDF p.64, block 685 -->

Confirmer les résultats du test

<!-- Source EN PDF p.64, block 686 -->

À la fin des tests, veuillez confirmer que si la machine fonctionne correctement, si le fishjoy fonctionne normalement, le résultat du stressapptest est PASS ou FAIL. Le stressapptest imprimera un journal toutes les 10 secondes et le journal affichera le reste de la durée du test. Une fois terminé, le résultat sera imprimé. Si le test réussit, le message "Statut : RÉUSSI - veuillez vérifier qu'aucune erreur n'a été corrigée" s'affichera. Si le test échoue, le message "Statut : FAIL - test a découvert des problèmes matériels" s'affichera.

<!-- Source EN PDF p.64, block 687 -->

7\. Exécutez le programme memtester, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.64, block 688 -->

Exécuter le programme memtester

<!-- Source EN PDF p.64, block 689 -->

Description des paramètres clés pour le testeur de mémoire :

<!-- Source EN PDF p.64, block 690 -->

`<mem>`m: Spécifiez la taille de l'espace mémoire à allouer pour les essais, en MB.

<!-- Source EN PDF p.64, block 691 -->

Par exemple :

<!-- Source EN PDF p.65, block 692 -->

Si l'espace mémoire disponible pour memtester est 3084MB, exécutez la commande suivante :

<!-- Source EN PDF p.65, block 693 -->

```text
<rkxxxx:/ #> /data/memtester 3084m
```

<!-- Source EN PDF p.65, block 694 -->

Confirmez le résultat du test.

<!-- Source EN PDF p.65, block 695 -->

À la fin des tests, veuillez confirmer si la machine fonctionne correctement, si le fishjoy fonctionne normalement et si le memtester signale des erreurs. Le memtester du fichier de test DDR a été modifié, il sera arrêté automatiquement si une erreur est détectée. Si le testeur de mémoire fonctionne pendant plus de 12 heures, cela indique qu'aucune erreur n'a été détectée dans le processus de test.

<!-- Source EN PDF p.65, block 696 -->

Si le testeur de mémoire ne trouve aucune erreur, il continuera à imprimer le journal suivant :

<!-- Source EN PDF p.65, block 697 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.65, block 698 -->

Si une erreur est trouvée dans le memtester, il arrêtera automatiquement le test et sortira. Le journal sera imprimé comme suit :

<!-- Source EN PDF p.65, block 699 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.65, block 700 -->

#### 3.1.5 Mise à l'échelle de la fréquence DDR du système d'exploitation Android {#315-android-os-ddr-frequency-scaling}

<!-- Source EN PDF p.65, block 701 -->

1\. Ouvrez la pêche.

<!-- Source EN PDF p.65, block 702 -->

2\. Basculez vers l’utilisateur root pour obtenir les autorisations.

<!-- Source EN PDF p.65, block 703 -->

```text
<rkxxxx:/$> su
```

<!-- Source EN PDF p.65, block 704 -->

3\. Exécutez Memtester dans les coulisses.

<!-- Source EN PDF p.65, block 705 -->

Description des paramètres clés pour le testeur de mémoire :

<!-- Source EN PDF p.65, block 706 -->

`<mem>`m: Spécifiez la taille de l'espace mémoire à allouer pour les essais, en MB.

<!-- Source EN PDF p.66, block 707 -->

Par exemple :

<!-- Source EN PDF p.66, block 708 -->

Pour connaître la méthode permettant d'obtenir la taille de l'espace mémoire disponible pour les tests DDR, veuillez vous référer aux instructions pertinentes dans la section précédente « Fixer le test de fréquence DDR ».

<!-- Source EN PDF p.66, block 709 -->

Si l'espace mémoire disponible pour memtester est 3084MB, exécutez la commande suivante :

<!-- Source EN PDF p.66, block 710 -->

```text
<rkxxxx:/ #> /data/memtester 3084m
```

<!-- Source EN PDF p.66, block 711 -->

4\. Exécutez des scripts de test.

<!-- Source EN PDF p.66, block 712 -->

```text
<rkxxxx9:/ #> /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.66, block 713 -->

Remarque : Pendant le test à fréquence variable, lorsque la fréquence est forcée de changer, la machine peut rencontrer des phénomènes tels que le scintillement de l'écran pour des raisons telles qu'une bande passante insuffisante, ce qui est normal.

<!-- Source EN PDF p.66, block 714 -->

5\. Confirmez le résultat du test, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.66, block 715 -->

Confirmant si le fishjoy fonctionne normalement et si la machine fonctionne correctement.

<!-- Source EN PDF p.66, block 716 -->

Confirmer si le programme de mise à l'échelle de fréquence fonctionne normalement et si le journal de mise à l'échelle de fréquence est imprimé normalement.

<!-- Source EN PDF p.66, block 717 -->

journal par exemple :

<!-- Source EN PDF p.66, block 718 -->

```text
DDR freq will change to 600000000 8786
already change to 600000000 done
DDR freq will change to 800000000 8787
already change to 800000000 done
DDR freq will change to 200000000 8788
already change to 200000000 done
```

<!-- Source EN PDF p.66, block 719 -->

Confirmant que le testeur de mémoire fonctionne correctement.

<!-- Source EN PDF p.66, block 720 -->

Envoi de la commande `<rkxxxx:/ #>` ps \ , grep memtester pour confirmer si le memtester est toujours en cours d'exécution.

<!-- Source EN PDF p.66, block 721 -->

Par exemple :

<!-- Source EN PDF p.66, block 722 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.66, block 723 -->

#### 3.1.6 Test de redémarrage du système d'exploitation Android {#316-android-os-reboot-test}

<!-- Source EN PDF p.66, block 724 -->

Test de redémarrage via la calculatrice

<!-- Source EN PDF p.66, block 725 -->

Pour éviter que la machine ne s'endort, faites sauter l'interface de verrouillage et entrez directement l'interface principale en paramétrant->sécurité->set screen lock->Aucun. En même temps, la machine de réglage par Setting- >Dsiplay->Sleep->Ne dormez jamais pour rester éveillé.

<!-- Source EN PDF p.66, block 726 -->

Ouvrez la calculatrice, saisissez « 83991906 = », puis cliquez sur « RebootTest ». La durée du test doit être supérieure à 12 heures.

<!-- Source EN PDF p.67, block 727 -->

#### 3.1.7 Test de veille du système d'exploitation Android {#317-android-os-sleep-test}

<!-- Source EN PDF p.67, block 728 -->

Pour RK3399 LPDDR4, ce test est obligatoire. Ce test est facultatif pour d'autres types de DDR et d'autres plateformes.

<!-- Source EN PDF p.67, block 729 -->

Test de sommeil via la calculatrice

<!-- Source EN PDF p.67, block 730 -->

Débranchez le câble USB connecté à ADB. Ouvrez la calculatrice, saisissez « 83991906 = », puis cliquez sur « SleepTest ». La durée du test sera supérieure à 12 heures.

<!-- Source EN PDF p.67, block 731 -->

### 3.2 Processus de vérification DDR du système d'exploitation Linux {#32-linux-os-ddr-verification-process}

<!-- Source EN PDF p.67, block 732 -->

#### 3.2.1 Firmware de test de compilation du système d'exploitation Linux {#321-linux-os-compile-test-firmware}

<!-- Source EN PDF p.67, block 733 -->

Tout d’abord, nous devons activer la fonction de mise à l’échelle de la fréquence DDR. Ouvrez le fichier DTS au niveau de la carte de la machine de test, recherchez les nœuds dfi et dmc et configurez status = "okay" .

<!-- Source EN PDF p.67, block 734 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    status = "okay";
    ...
};
```

<!-- Source EN PDF p.67, block 735 -->

Voici une brève introduction pour le firmware de mise à l'échelle de fréquence DDR. Si vous en avez besoin, veuillez consulter la section « Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau » dans « Rockchip_Developer_Guide_DDR_EN » pour plus de détails.

<!-- Source EN PDF p.67, block 736 -->

#### 3.2.2 Environnement de test de configuration du système d'exploitation Linux {#322-linux-os-set-up-test-environment}

<!-- Source EN PDF p.67, block 737 -->

##### 3.2.2.1 Téléchargement du micrologiciel {#3221-firmware-download}

<!-- Source EN PDF p.67, block 738 -->

Avant le test, vous devez connaître les informations suivantes :

<!-- Source EN PDF p.67, block 739 -->

1\. Système d'exploitation 32 bits ou système d'exploitation 64 bits

<!-- Source EN PDF p.67, block 740 -->

2\. La capacité DDR totale de la machine de test. (512MB ou 1GB ou 2GB...)

<!-- Source EN PDF p.67, block 741 -->

3\. Pour le test à fréquence fixe, le DDR doit exécuter la fréquence maximale. (533MHz ou 1560MHz ou 2112MHz ...)

<!-- Source EN PDF p.67, block 742 -->

##### 3.2.2.2 Configuration de l'environnement {#3222-set-up-environment}

<!-- Source EN PDF p.67, block 743 -->

Le firmware du SDK est livré avec « ROCKCHIPS TEST TOOLS » situé dans le répertoire /rockchip-test.

<!-- Source EN PDF p.68, block 744 -->

Pour les logiciels tiers dont le firmware ne comprend pas les «ROCKCHIPS TEST TOOLS» (c.-à-d. que le répertoire /rockchip-test est manquant), veuillez copier manuellement les fichiers suivants depuis les fichiers de ressources de test DDR vers la machine. Certains scripts peuvent nécessiter du personnel technique pour effectuer le portage et l'adaptation:

<!-- Source EN PDF p.68, block 745 -->

```text
1. linux_ddr_test_files/ddr_freq_scaling.sh
```

<!-- Source EN PDF p.68, block 746 -->

```text
2. linux_ddr_test_files/test_stress_glmark2.sh
```

<!-- Source EN PDF p.68, block 747 -->

```text
3. linux_ddr_test_files/auto_reboot.sh
```

<!-- Source EN PDF p.68, block 748 -->

```text
4. linux_ddr_test_files/suspend_resume.sh
```

<!-- Source EN PDF p.68, block 749 -->

5\. Si le firmware de la machine d'essai est Linux 64-bit, sélectionnez static_stressapptest/stressapptest_64bit , static_stressapptest/memtester_64bit . Si le firmware est Linux 32-bit, sélectionnez static_stressapptest/stressapptest_32bit , static_stressapptest/memtester_32bit .

<!-- Source EN PDF p.68, block 750 -->

#### 3.2.3 Système d'exploitation Linux Vérifier la capacité DDR {#323-linux-os-verify-ddr-capacity}

<!-- Source EN PDF p.68, block 751 -->

Vérifiez si la capacité MemTotal correspond à la capacité réelle de la machine de test par root@rkxxxx:/# cat /proc/meminfo

<!-- Source EN PDF p.68, block 752 -->

journal par exemple :

<!-- Source EN PDF p.68, block 753 -->

```text
root@rkxxxx:/# cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.68, block 754 -->

512MB est approximativement égal à 533504 Ko

<!-- Source EN PDF p.68, block 755 -->

1GB est approximativement égal à 1048576 Ko

<!-- Source EN PDF p.68, block 756 -->

1.5GB est approximativement égal à 1582080 Ko

<!-- Source EN PDF p.68, block 757 -->

2GB est approximativement égal à 2097152 Ko

<!-- Source EN PDF p.68, block 758 -->

3GB est approximativement égal à 3145728 Ko

<!-- Source EN PDF p.68, block 759 -->

4GB est approximativement égal à 4194304 Ko

<!-- Source EN PDF p.68, block 760 -->

En raison de la différence dans la gestion de l'allocation de mémoire système, un léger écart est normal.

<!-- Source EN PDF p.68, block 761 -->

#### 3.2.4 Test de fréquence DDR de correction du système d'exploitation Linux {#324-linux-os-fix-ddr-frequency-test}

<!-- Source EN PDF p.68, block 762 -->

1\. Ouvrez le glmark2 ou une autre application impliquant un GPU ou un NPU et pouvant s'exécuter en continu.

<!-- Source EN PDF p.68, block 763 -->

```text
root@rkxxxx:/# /rockchip-test/gpu/test_stress_glmark2.sh > /dev/null &
```

<!-- Source EN PDF p.68, block 764 -->

2\. Correction de la fréquence DDR.

<!-- Source EN PDF p.68, block 765 -->

Veuillez définir la fréquence DDR maximale prise en charge par la machine de test.

<!-- Source EN PDF p.68, block 766 -->

Par exemple :

<!-- Source EN PDF p.68, block 767 -->

Si besoin, exécutez 1332MHz.

<!-- Source EN PDF p.69, block 768 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh 1332000000
```

<!-- Source EN PDF p.69, block 769 -->

Si besoin, exécutez 1056MHz.

<!-- Source EN PDF p.69, block 770 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh 1056000000
```

<!-- Source EN PDF p.69, block 771 -->

3\. Vérifiez que la fréquence est correcte.

<!-- Source EN PDF p.69, block 772 -->

journal par exemple :

<!-- Source EN PDF p.69, block 773 -->

```text
root@rkxxxx:/# cat /sys/class/devfreq/dmc/cur_freq
1332000000
```

<!-- Source EN PDF p.69, block 774 -->

4\. Obtenez la taille de l’espace mémoire libre disponible pour les tests DDR.

<!-- Source EN PDF p.69, block 775 -->

Utilisez la commande free -m pour vérifier l'utilisation de la mémoire système. Généralement, 90 % de la mémoire disponible pour le lancement de nouvelles applications (c'est-à-dire la valeur « disponible ») est utilisée pour les tests DDR.

<!-- Source EN PDF p.69, block 776 -->

journal par exemple :

<!-- Source EN PDF p.69, block 777 -->

```text
root@rkxxxx:/# free -m
               total used free shared buff/cache available
Mem: 3909 433 3294 9 181 3427
Swap: 0 0 0
```

<!-- Source EN PDF p.69, block 778 -->

Si la quantité actuelle de mémoire disponible pour le lancement de nouvelles applications (c'est-à-dire la valeur « disponible ») est 3427MB, la taille de l'espace mémoire sélectionné pour les tests DDR est 3427MB \* 0,9 = 3084MB.

> Comparaison des sources : le paragraphe chinois correspondant indique 3427MB disponible mais calcule 3294MB*0,9=3084MB. Cette source anglaise utilise 3427MB*0.9 ; l'écart est enregistré plutôt que réconcilié en silence.

<!-- Source EN PDF p.69, block 779 -->

5\. Exécutez le programme stressapptest, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.69, block 780 -->

Exécuter le programme stressapptest

<!-- Source EN PDF p.69, block 781 -->

Descriptions des paramètres clés pour stressapptest :

<!-- Source EN PDF p.69, block 782 -->

-M Mo octets : spécifiez la taille de l'espace mémoire à allouer pour les tests, en Mo.

<!-- Source EN PDF p.69, block 783 -->

-s secondes : Spécifiez la durée du test en secondes. Pour un test de 12 heures, utilisez 43 200 secondes.

<!-- Source EN PDF p.69, block 784 -->

Par exemple :

<!-- Source EN PDF p.69, block 785 -->

Si l'espace mémoire disponible pour stressapptest est 3084MB et que vous souhaitez exécuter le test pendant 12 heures (43 200 secondes), exécutez la commande suivante :

<!-- Source EN PDF p.69, block 786 -->

```text
root@rkxxxx:/# stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 3084
```

<!-- Source EN PDF p.69, block 787 -->

Confirmer les résultats du test

<!-- Source EN PDF p.69, block 788 -->

À la fin des tests, veuillez confirmer que si la machine fonctionne correctement, si le glmark2 fonctionne normalement, le résultat du stressapptest est PASS ou FAIL. Le stressapptest imprimera un journal toutes les 10 secondes et le journal affichera le reste de la durée du test. Une fois terminé, le résultat sera imprimé. Si le test réussit, le message "Statut : RÉUSSI - veuillez vérifier qu'aucune erreur n'a été corrigée" s'affichera. Si le test échoue, le message "Statut : FAIL - test a découvert des problèmes matériels" s'affichera.

<!-- Source EN PDF p.70, block 789 -->

6\. Exécutez le programme memtester, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.70, block 790 -->

Exécuter le programme memtester

<!-- Source EN PDF p.70, block 791 -->

Description des paramètres clés pour le testeur de mémoire :

<!-- Source EN PDF p.70, block 792 -->

`<mem>`m: Spécifiez la taille de l'espace mémoire à allouer pour les essais, en MB.

<!-- Source EN PDF p.70, block 793 -->

Par exemple :

<!-- Source EN PDF p.70, block 794 -->

Si l'espace mémoire disponible pour memtester est 3084MB, exécutez la commande suivante :

<!-- Source EN PDF p.70, block 795 -->

```text
root@rkxxxx:/# memtester 3084m
```

<!-- Source EN PDF p.70, block 796 -->

Confirmez le résultat du test.

<!-- Source EN PDF p.70, block 797 -->

À la fin des tests, veuillez confirmer si la machine fonctionne correctement, si le glmark2 fonctionne normalement et si le memtester signale des erreurs. Le memtester du fichier de test DDR a été modifié, il sera arrêté automatiquement si une erreur est détectée. Si le testeur de mémoire fonctionne pendant plus de 12 heures, cela indique qu'aucune erreur n'a été détectée dans le processus de test.

<!-- Source EN PDF p.70, block 798 -->

Si le testeur de mémoire ne trouve aucune erreur, il continuera à imprimer le journal suivant :

<!-- Source EN PDF p.70, block 799 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.70, block 800 -->

Si une erreur est trouvée dans le memtester, il arrêtera automatiquement le test et sortira. Le journal sera imprimé comme suit :

<!-- Source EN PDF p.70, block 801 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.71, block 802 -->

#### 3.2.5 Mise à l'échelle de la fréquence DDR du système d'exploitation Linux {#325-linux-os-ddr-frequency-scaling}

<!-- Source EN PDF p.71, block 803 -->

1\. Ouvrez le glmark2 ou une autre application impliquant un GPU ou un NPU et pouvant s'exécuter en continu.

<!-- Source EN PDF p.71, block 804 -->

```text
root@rkxxxx:/# /rockchip-test/gpu/test_stress_glmark2.sh > /dev/null &
```

<!-- Source EN PDF p.71, block 805 -->

2\. Exécutez Memtester dans les coulisses.

<!-- Source EN PDF p.71, block 806 -->

Description des paramètres clés pour le testeur de mémoire :

<!-- Source EN PDF p.71, block 807 -->

`<mem>`m: Spécifiez la taille de l'espace mémoire à allouer pour les essais, en MB.

<!-- Source EN PDF p.71, block 808 -->

Par exemple :

<!-- Source EN PDF p.71, block 809 -->

Pour connaître la méthode permettant d'obtenir la taille de l'espace mémoire disponible pour les tests DDR, veuillez vous référer aux instructions pertinentes dans la section précédente « Fixer le test de fréquence DDR ».

<!-- Source EN PDF p.71, block 810 -->

Si l'espace mémoire disponible pour memtester est 3084MB, exécutez la commande suivante :

<!-- Source EN PDF p.71, block 811 -->

```text
root@rkxxxx:/# memtester 3084m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.71, block 812 -->

3\. Exécutez des scripts de test.

<!-- Source EN PDF p.71, block 813 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh
```

<!-- Source EN PDF p.71, block 814 -->

Remarque : Pendant le test à fréquence variable, lorsque la fréquence est forcée de changer, la machine peut rencontrer des phénomènes tels que le scintillement de l'écran pour des raisons telles qu'une bande passante insuffisante, ce qui est normal.

<!-- Source EN PDF p.71, block 815 -->

4\. Confirmez le résultat du test, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.71, block 816 -->

Confirmant si le glmark2 fonctionne normalement et si la machine fonctionne correctement.

<!-- Source EN PDF p.71, block 817 -->

Confirmer si le programme de mise à l'échelle de fréquence fonctionne normalement et si le journal de mise à l'échelle de fréquence est imprimé normalement.

<!-- Source EN PDF p.71, block 818 -->

journal par exemple :

<!-- Source EN PDF p.71, block 819 -->

```text
cnt: 2315, ddr freq: success change to 528000000 Hz
cnt: 2316, ddr freq: success change to 528000000 Hz
cnt: 2317, ddr freq: success change to 1332000000 Hz
```

<!-- Source EN PDF p.71, block 820 -->

Confirmant que le testeur de mémoire fonctionne correctement.

<!-- Source EN PDF p.71, block 821 -->

Envoi root@rkxxxx:/# ps \| commande grep memtester pour confirmer si le memtester est toujours en cours d'exécution.

<!-- Source EN PDF p.71, block 822 -->

Par exemple :

<!-- Source EN PDF p.71, block 823 -->

```text
root@rkxxxx:/# ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.72, block 824 -->

#### 3.2.6 Test de redémarrage du système d'exploitation Linux {#326-linux-os-reboot-test}

<!-- Source EN PDF p.72, block 825 -->

1\. Exécutez des scripts de test.

<!-- Source EN PDF p.72, block 826 -->

```text
root@rkxxxx:/# /rockchip-test/auto_reboot/auto_reboot.sh
```

<!-- Source EN PDF p.72, block 827 -->

2\. Exécutez le test pendant plus de 12 heures et vérifiez si l'appareil fonctionne correctement. Vous pouvez arrêter le test à l'aide de la commande suivante.

<!-- Source EN PDF p.72, block 828 -->

```text
root@rkxxxx:/# echo off > /userdata/rockchip-test/reboot_cnt
```

<!-- Source EN PDF p.72, block 829 -->

#### 3.2.7 Test de veille du système d'exploitation Linux {#327-linux-os-sleep-test}

<!-- Source EN PDF p.72, block 830 -->

1\. Exécutez des scripts de test.

<!-- Source EN PDF p.72, block 831 -->

```text
root@rkxxxx:/# /rockchip-test/suspend_resume/suspend_resume.sh
```

<!-- Source EN PDF p.72, block 832 -->

2\. Exécutez le test pendant plus de 12 heures et vérifiez si l'appareil fonctionne correctement.

<!-- Source EN PDF p.72, block 833 -->

### 3.3 Processus de vérification Linux 3.10 DDR {#33-linux-310-ddr-verification-process}

<!-- Source EN PDF p.72, block 834 -->

#### 3.3.1 Linux 3.10 Compiler le micrologiciel de test {#331-linux-310-compile-test-firmware}

<!-- Source EN PDF p.72, block 835 -->

Veuillez configurer le menuconfig du code du noyau, entrer le Type de système, choisir et ouvrir DDR Test et pm_tests.

<!-- Source EN PDF p.72, block 836 -->

```text
menuconfig
System Type --->
  [*] /sys/pm_tests/ support
  [*] DDR Test
```

<!-- Source EN PDF p.72, block 837 -->

S'il n'y a pas d'option de support [] /sys/pm_tests/ dans menuconfig , veuillez consulter les sections « Comment corriger la fréquence DDR » et « Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau » dans « Rockchip_Developer_Guide_DDR_EN » pour compiler le firmware de fréquence DDR fixe ou à échelle.

<!-- Source EN PDF p.72, block 838 -->

#### 3.3.2 Linux 3.10 Configurer l'environnement de test {#332-linux-310-set-up-test-environment}

<!-- Source EN PDF p.72, block 839 -->

##### 3.3.2.1 Télécharger le micrologiciel {#3321-download-firmware}

<!-- Source EN PDF p.72, block 840 -->

Avant le test, vous devez connaître les informations suivantes :

<!-- Source EN PDF p.72, block 841 -->

1\. Le firmware de test pour les informations sur la version Android. (ex : android4.4, android5.0, android6.0, android7.1...)

<!-- Source EN PDF p.73, block 842 -->

2\. Système d'exploitation 32 bits ou système d'exploitation 64 bits

<!-- Source EN PDF p.73, block 843 -->

3\. La capacité DDR totale de la machine. (ex : 512MB ou 1GB ou 2GB...)

<!-- Source EN PDF p.73, block 844 -->

4\. Pour un test à fréquence fixe, la fréquence maximale du DDR doit être exécutée. (ex : 456MHz ou 533MHz...)

<!-- Source EN PDF p.73, block 845 -->

5\. Pour un test de fréquence mis à l'échelle, la plage de fréquences du DDR doit être exécutée. (ex : 200MHz - 456MHz ou 200MHz- 533MHz ...)

<!-- Source EN PDF p.73, block 846 -->

##### 3.3.2.2 Configuration automatique de l'environnement de test {#3322-automatically-set-up-test-environment}

<!-- Source EN PDF p.73, block 847 -->

Entrez le répertoire "linux3.10_ddr_test_files" du fichier de test DDR, double-cliquez directement sur push_files.bat, sélectionnez et entrez 1 ou 2 selon les conseils de script et le type de firmware. Ensuite, attendez que l'environnement de test soit terminé automatiquement. S'il n'y a pas d'erreur signalée, vous pouvez sauter la section "Configurer manuellement l'environnement de test".

<!-- Source EN PDF p.73, block 848 -->

##### 3.3.2.3 Configuration manuelle de l'environnement de test {#3323-manually-set-up-test-environment}

<!-- Source EN PDF p.73, block 849 -->

Si la configuration de l'environnement de test échoue automatiquement, vous pouvez le faire manuellement. Veuillez sélectionner et installer les fichiers suivants dans le répertoire "linux3.10_ddr_test_files".

<!-- Source EN PDF p.73, block 850 -->

1\. Installez FishingJoy.

<!-- Source EN PDF p.73, block 851 -->

```text
<adb_tool> adb.exe install fishingjoy1.apk
```

<!-- Source EN PDF p.73, block 852 -->

2\. Poussez Google stressapptest.

<!-- Source EN PDF p.73, block 853 -->

Veuillez pousser la version correspondante de stressapptest en fonction de la version du firmware.

<!-- Source EN PDF p.73, block 854 -->

```text
<adb_tool> adb.exe root
<adb_tool> adb.exe remount
<adb_tool> adb.exe push libstlport.so /system/lib/libstlport.so
<adb_tool> adb.exe shell chmod 644 /system/lib/libstlport.so
```

<!-- Source EN PDF p.73, block 855 -->

Si la version du firmware est android4.4, veuillez sélectionner stressapptest_android4.4 pour pousser.

<!-- Source EN PDF p.73, block 856 -->

```text
<adb_tool> adb.exe push stressapptest_android4.4 /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.73, block 857 -->

Si la version du firmware n'est pas Android4.4, veuillez sélectionner stressapptest pour pousser.

<!-- Source EN PDF p.73, block 858 -->

```text
<adb_tool> adb.exe push stressapptest /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.73, block 859 -->

3\. Poussez le testeur de mémoire.

<!-- Source EN PDF p.73, block 860 -->

Veuillez pousser le testeur de mémoire correspondant en fonction de la version du firmware.

<!-- Source EN PDF p.73, block 861 -->

Par exemple :

<!-- Source EN PDF p.73, block 862 -->

Si le firmware de la machine de test est Linux 32bit, sélectionnez memtester_32bit pour pousser.

<!-- Source EN PDF p.74, block 863 -->

```text
<adb_tool> adb.exe push memtester_32bit /data/memtester
<adb_tool> adb.exe shell chmod 644 /data/memtester
```

<!-- Source EN PDF p.74, block 864 -->

Si le firmware de la machine de test est Linux 64bit, sélectionnez memtester_64bit pour pousser.

<!-- Source EN PDF p.74, block 865 -->

```text
<adb_tool> adb.exe push memtester_64bit /data/memtester
<adb_tool> adb.exe shell chmod 644 /data/memtester
```

<!-- Source EN PDF p.74, block 866 -->

4\. Synchronisation

<!-- Source EN PDF p.74, block 867 -->

```text
<adb_tool> adb.exe shell sync
```

<!-- Source EN PDF p.74, block 868 -->

#### 3.3.3 Linux 3.10 Vérifier la capacité DDR {#333-linux-310-verify-ddr-capacity}

<!-- Source EN PDF p.74, block 869 -->

Vérifier si la capacité MemTotal correspond à la capacité réelle de la machine d'essai par `<rkxxxx:/ $>` cat /proc/meminfo

<!-- Source EN PDF p.74, block 870 -->

journal par exemple :

<!-- Source EN PDF p.74, block 871 -->

```text
<rkxxxx:/ $> cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.74, block 872 -->

512MB est approximativement égal à 533504 Ko

<!-- Source EN PDF p.74, block 873 -->

1GB est approximativement égal à 1048576 Ko

<!-- Source EN PDF p.74, block 874 -->

1.5GB est approximativement égal à 1582080 Ko

<!-- Source EN PDF p.74, block 875 -->

2GB est approximativement égal à 2097152 Ko

<!-- Source EN PDF p.74, block 876 -->

3GB est approximativement égal à 3145728 Ko

<!-- Source EN PDF p.74, block 877 -->

4GB est approximativement égal à 4194304 Ko

<!-- Source EN PDF p.74, block 878 -->

En raison de la différence dans la gestion de l'allocation de mémoire système, un léger écart est normal.

<!-- Source EN PDF p.74, block 879 -->

#### 3.3.4 Linux 3.10 Correction du test de fréquence DDR {#334-linux-310-fix-ddr-frequency-test}

<!-- Source EN PDF p.74, block 880 -->

1\. Ouvrez la pêche.

<!-- Source EN PDF p.74, block 881 -->

2\. Envoyez la commande su depuis la console série.

<!-- Source EN PDF p.74, block 882 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.74, block 883 -->

3\. Correction de la fréquence DDR.

<!-- Source EN PDF p.74, block 884 -->

Veuillez définir la fréquence DDR maximale prise en charge par la machine de test.

<!-- Source EN PDF p.74, block 885 -->

par exemple :

<!-- Source EN PDF p.74, block 886 -->

Si la fréquence DDR maximale est de 533MHz.

<!-- Source EN PDF p.75, block 887 -->

```text
<rkxxxx:/ #> echo set clk_ddr 533000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.75, block 888 -->

4\. Faites le test Google stressapptest, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.75, block 889 -->

Si la capacité totale est de 512MB, appliquez 64MB pour le stressapptest.

<!-- Source EN PDF p.75, block 890 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 64
```

<!-- Source EN PDF p.75, block 891 -->

Si la capacité totale est de 1GB, appliquez 128MB pour le stressapptest.

<!-- Source EN PDF p.75, block 892 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 128
```

<!-- Source EN PDF p.75, block 893 -->

Si la capacité totale est de 2GB, appliquez 256MB pour le stressapptest.

<!-- Source EN PDF p.75, block 894 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 256
```

<!-- Source EN PDF p.75, block 895 -->

Si la capacité totale est de 4MB, appliquez 512MB pour le stressapptest.

<!-- Source EN PDF p.75, block 896 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 512
```

<!-- Source EN PDF p.75, block 897 -->

5\. Confirmez le résultat du test.

<!-- Source EN PDF p.75, block 898 -->

À la fin des tests, veuillez confirmer que si la machine fonctionne correctement, si le fishjoy fonctionne normalement, le résultat du stressapptest est PASS ou FAIL. Le stressapptest imprimera un journal toutes les 10 secondes et le journal affichera le reste de la durée du test. Une fois terminé, le résultat sera imprimé. En cas de réussite, il affichera Statut : PASS. En cas d'échec, il imprimera Statut : FAIL.

<!-- Source EN PDF p.75, block 899 -->

6\. Faites un test memtester, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.75, block 900 -->

Si la capacité totale est de 512MB, appliquez 64MB pour le memtester.

<!-- Source EN PDF p.75, block 901 -->

```text
<rkxxxx:/ #> /data/memtester 64m
```

<!-- Source EN PDF p.75, block 902 -->

Si la capacité totale est de 1GB, appliquez 128MB pour le memtester.

<!-- Source EN PDF p.75, block 903 -->

```text
<rkxxxx:/ #> /data/memtester 128m
```

<!-- Source EN PDF p.75, block 904 -->

Si la capacité totale est de 2GB, appliquez 256MB pour le memtester.

<!-- Source EN PDF p.75, block 905 -->

```text
<rkxxxx:/ #> /data/memtester 256m
```

<!-- Source EN PDF p.75, block 906 -->

Si la capacité totale est de 4GB, appliquez 512MB pour le memtester.

<!-- Source EN PDF p.75, block 907 -->

```text
<rkxxxx:/ #> /data/memtester 512m
```

<!-- Source EN PDF p.75, block 908 -->

7\. Confirmez le résultat du test.

<!-- Source EN PDF p.76, block 909 -->

À la fin des tests, veuillez confirmer si la machine fonctionne correctement, si le fishjoy fonctionne normalement et si le memtester signale des erreurs. Le testeur de mémoire dans le fichier de test DDR a été modifié, il sera automatiquement arrêté si une erreur est détectée dans le processus de test. Si le testeur de mémoire fonctionne pendant plus de 12 heures, cela indique qu'aucune erreur n'a été détectée dans le processus de test.

<!-- Source EN PDF p.76, block 910 -->

Si le testeur de mémoire ne trouve aucune erreur, il continuera à imprimer le journal suivant :

<!-- Source EN PDF p.76, block 911 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.76, block 912 -->

Si une erreur est trouvée dans le memtester, il arrêtera automatiquement le test et sortira. Le journal sera imprimé comme suit :

<!-- Source EN PDF p.76, block 913 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.76, block 914 -->

#### 3.3.5 Linux 3.10 Mise à l'échelle de la fréquence DDR {#335-linux-310-ddr-frequency-scaling}

<!-- Source EN PDF p.76, block 915 -->

Si la machine a déjà effectué le test de fréquence fixe, redémarrez la machine, sinon la commande de mise à l'échelle de fréquence suivante ne pourra pas continuer.

<!-- Source EN PDF p.76, block 916 -->

1\. Ouvrez la pêche.

<!-- Source EN PDF p.76, block 917 -->

2\. Envoyez la commande su depuis la console série.

<!-- Source EN PDF p.76, block 918 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.76, block 919 -->

3\. Exécutez Memtester dans les coulisses.

<!-- Source EN PDF p.76, block 920 -->

Si la capacité totale est de 512MB, appliquez 64MB pour le memtester.

<!-- Source EN PDF p.76, block 921 -->

```text
<rkxxxx:/ #> /data/memtester 64m > /data/_log.txt &
```

<!-- Source EN PDF p.76, block 922 -->

Si la capacité totale est de 1GB, appliquez 128MB pour le memtester.

<!-- Source EN PDF p.77, block 923 -->

```text
<rkxxxx:/ #> /data/memtester 128m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 924 -->

Si la capacité totale est de 2GB, appliquez 256MB pour le memtester.

<!-- Source EN PDF p.77, block 925 -->

```text
<rkxxxx:/ #> /data/memtester 256m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 926 -->

Si la capacité totale est de 4GB, appliquez 512MB pour le memtester.

<!-- Source EN PDF p.77, block 927 -->

```text
<rkxxxx:/ #> /data/memtester 512m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 928 -->

4\. Exécutez la commande de mise à l'échelle de fréquence.

<!-- Source EN PDF p.77, block 929 -->

Fréquence de réglage en fonction de la plage de fréquences DDR prise en charge par la machine de test.

<!-- Source EN PDF p.77, block 930 -->

Par exemple :

<!-- Source EN PDF p.77, block 931 -->

Si la machine de test prend en charge une plage de 200 MHZ à 533MHz.

<!-- Source EN PDF p.77, block 932 -->

```text
<rkxxxx:/ #> echo 'a:200M-533M-1000000T' > proc/driver/ddr_ts
```

<!-- Source EN PDF p.77, block 933 -->

5\. Confirmez le résultat du test, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.77, block 934 -->

Confirmant si le fishjoy fonctionne normalement et si la machine fonctionne correctement.

<!-- Source EN PDF p.77, block 935 -->

Confirmer si le programme de mise à l'échelle de fréquence fonctionne normalement et si le journal de mise à l'échelle de fréquence s'imprime normalement.

<!-- Source EN PDF p.77, block 936 -->

Confirmer que le memtester fonctionne correctement. Envoi de la commande `<rkxxxx:/ #>` ps \ , grep memtester pour confirmer si le memtester est toujours en cours d'exécution.

<!-- Source EN PDF p.77, block 937 -->

Par exemple :

<!-- Source EN PDF p.77, block 938 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.77, block 939 -->

#### 3.3.6 Test de redémarrage Linux 3.10 {#336-linux-310-reboot-test}

<!-- Source EN PDF p.77, block 940 -->

Ouvrez la calculatrice, saisissez « 83991906 = » et cliquez sur « RebootTest ». La durée du test doit être supérieure à 12 heures.

<!-- Source EN PDF p.77, block 941 -->

### 3.4 Processus de vérification du DDR RV1108 {#34-rv1108-ddr-verification-process}

<!-- Source EN PDF p.77, block 942 -->

#### 3.4.1 Firmware d'essai RV1108 Compile {#341-rv1108-test-firmware-compile}

<!-- Source EN PDF p.77, block 943 -->

Veuillez configurer le menuconfig du code du noyau, entrer Type système et sélectionner DDR Test et pm_tests .

<!-- Source EN PDF p.78, block 944 -->

```text
menuconfig
System Type --->
  [*] /sys/pm_tests/ support
  [*] DDR Test
```

<!-- Source EN PDF p.78, block 945 -->

S'il n'y a pas d'option de support [] /sys/pm_tests/ dans menuconfig, veuillez consulter les sections « Comment corriger la fréquence DDR » et « Comment activer/désactiver la fonction de calibrage de fréquence DDR dans le noyau » dans « Rockchip_Developer_Guide_DDR » pour compiler le firmware de fréquence DDR fixe ou à échelle.

<!-- Source EN PDF p.78, block 946 -->

#### 3.4.2 Environnement d'essai de configuration RV1108 {#342-rv1108-set-up-test-environment}

<!-- Source EN PDF p.78, block 947 -->

Veuillez copier stressapptest et memtester_32bit du répertoire "rv1108_ddr_test_files" dans le répertoire SD root/, et brancher la carte dans le tableau de test.

<!-- Source EN PDF p.78, block 948 -->

#### 3.4.3 RV1108 Vérifier la capacité de DDR {#343-rv1108-verify-ddr-capacity}

<!-- Source EN PDF p.78, block 949 -->

Vérifier si la capacité MemTotal correspond à la capacité réelle de la machine d'essai par `<rv1108:/ #>` cat /proc/meminfo

<!-- Source EN PDF p.78, block 950 -->

journal par exemple :

<!-- Source EN PDF p.78, block 951 -->

```text
<rv1108:/ #> cat /proc/meminfo
MemTotal: 133376 kB
```

<!-- Source EN PDF p.78, block 952 -->

64MB est approximativement égal à 66688 Ko

<!-- Source EN PDF p.78, block 953 -->

128MB est approximativement égal à 133376 Ko

<!-- Source EN PDF p.78, block 954 -->

256MB est approximativement égal à 266752 Ko

<!-- Source EN PDF p.78, block 955 -->

512MB est approximativement égal à 533504 Ko

<!-- Source EN PDF p.78, block 956 -->

En raison de la différence dans la gestion de l'allocation de mémoire système, un léger écart est normal.

<!-- Source EN PDF p.78, block 957 -->

#### 3.4.4 Essai de fréquence de DDR de la correction RV1108 {#344-rv1108-fix-ddr-frequency-test}

<!-- Source EN PDF p.78, block 958 -->

1\. Correction de la fréquence DDR.

<!-- Source EN PDF p.78, block 959 -->

Veuillez définir la fréquence DDR maximale prise en charge par la machine de test.

<!-- Source EN PDF p.78, block 960 -->

Par exemple :

<!-- Source EN PDF p.78, block 961 -->

Si la fréquence DDR maximale prise en charge par la machine de test est 800MHz.

<!-- Source EN PDF p.78, block 962 -->

```text
<rv1108:/ #> echo set clk_ddr 800000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.78, block 963 -->

2\. Faites le test Google stressapptest, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.78, block 964 -->

Si la capacité totale est de 128MB, appliquez 16MB pour le stressapptest. Généralement un huitième de la capacité totale.

<!-- Source EN PDF p.79, block 965 -->

```text
<rv1108:/ #> /mnt/sdcard/stressapptest -s 500 -i 1 -C 1 -W --stop_on_errors -M 16
```

<!-- Source EN PDF p.79, block 966 -->

3\. Confirmez le résultat du test.

<!-- Source EN PDF p.79, block 967 -->

À la fin des tests, veuillez confirmer que si la machine fonctionne correctement, le résultat du stressapptest est RÉUSSITE ou ÉCHEC. Le stressapptest imprimera un journal toutes les 10 secondes et le journal affichera le reste de la durée du test. Une fois terminé, le résultat sera imprimé. En cas de réussite, il affichera Statut : PASS. En cas d'échec, il imprimera Statut : FAIL.

<!-- Source EN PDF p.79, block 968 -->

4\. Faites un test memtester, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.79, block 969 -->

Si la capacité totale est de 128MB, appliquez 16MB pour le stressapptest. Généralement un huitième de la capacité totale.

<!-- Source EN PDF p.79, block 970 -->

```text
<rv1108:/ #> /mnt/sdcard/memtester_32bit 16m
```

<!-- Source EN PDF p.79, block 971 -->

5\. Confirmez le résultat du test.

<!-- Source EN PDF p.79, block 972 -->

À la fin des tests, veuillez confirmer si la machine fonctionne correctement et si le testeur de mémoire signale des erreurs. Le testeur de mémoire dans le fichier de test DDR a été modifié, il sera automatiquement arrêté si une erreur est détectée dans le processus de test. Si le testeur de mémoire fonctionne pendant plus de 12 heures, cela indique qu'aucune erreur n'a été détectée dans le processus de test.

<!-- Source EN PDF p.79, block 973 -->

Si le testeur de mémoire ne trouve aucune erreur, il continuera à imprimer le journal suivant :

<!-- Source EN PDF p.79, block 974 -->

```text
Loop 10:
     Stuck Address : ok
     Random Value : ok
     Compare XOR : ok
     Compare SUB : ok
     Compare MUL : ok
     Compare DIV : ok
     Compare OR : ok
     Compare AND : ok
     Sequential Increment: ok
     Solid Bits : ok
     Block Sequential : ok
     Checkerboard : ok
     Bit Spread : ok
     Bit Flip : ok
     Walking Ones : ok
     Walking Zeroes : ok
```

<!-- Source EN PDF p.79, block 975 -->

Si une erreur est trouvée dans le memtester, il arrêtera automatiquement le test et sortira. Le journal sera imprimé comme suit :

<!-- Source EN PDF p.79, block 976 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.80, block 977 -->

#### 3.4.5 Étalonnage de fréquence de DDR RV1108 {#345-rv1108-ddr-frequency-scaling}

<!-- Source EN PDF p.80, block 978 -->

Si la machine a déjà effectué le test de fréquence fixe, redémarrez la machine, sinon la commande de mise à l'échelle de fréquence suivante ne pourra pas continuer.

<!-- Source EN PDF p.80, block 979 -->

1\. Exécutez Memtester dans les coulisses.

<!-- Source EN PDF p.80, block 980 -->

Si la capacité totale est de 128MB, appliquez 16MB pour le memtester. Généralement un huitième de la capacité totale.

<!-- Source EN PDF p.80, block 981 -->

```text
<rv1108:/ #> /mnt/sdcard/memtester_32bit 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.80, block 982 -->

2\. Exécutez la commande de mise à l'échelle de fréquence.

<!-- Source EN PDF p.80, block 983 -->

La plage de fréquences du test va de 400MHz à la fréquence maximale de la machine.

<!-- Source EN PDF p.80, block 984 -->

Par exemple :

<!-- Source EN PDF p.80, block 985 -->

Si la machine de test pour exécuter la fréquence maximale DDR est 800MHz.

<!-- Source EN PDF p.80, block 986 -->

```text
<rv1108:/ #> echo 'a:400M-800M-1000000T' > proc/driver/ddr_ts
```

<!-- Source EN PDF p.80, block 987 -->

3\. Confirmez le résultat du test, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.80, block 988 -->

Confirmer si la machine fonctionne correctement.

<!-- Source EN PDF p.80, block 989 -->

Confirmer si le programme de mise à l'échelle de fréquence DDR fonctionne normalement et si le journal de mise à l'échelle de fréquence est imprimé normalement.

<!-- Source EN PDF p.80, block 990 -->

Confirmer que le memtester fonctionne correctement. Envoi de la commande `<rkxxxx:/ #>` ps \=" grep memtester" pour confirmer si le memtester est toujours en cours d'exécution.

<!-- Source EN PDF p.80, block 991 -->

Par exemple :

<!-- Source EN PDF p.80, block 992 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.80, block 993 -->

#### 3.4.6 Essai de redémarrage RV1108 {#346-rv1108-reboot-test}

<!-- Source EN PDF p.80, block 994 -->

Nous pouvons utiliser notre propre fonctionnalité de redémarrage : menu -> débogage -> test de redémarrage

<!-- Source EN PDF p.80, block 995 -->

### 3.5 Processus de vérification du DDR RK3308 {#35-rk3308-ddr-verification-process}

<!-- Source EN PDF p.80, block 996 -->

#### 3.5.1 RK3308 Vérifier la capacité de DDR {#351-rk3308-verify-ddr-capacity}

<!-- Source EN PDF p.80, block 997 -->

Vérifier si la capacité MemTotal correspond à la capacité réelle de la machine d'essai par `<rk3308:/ #>` cat /proc/meminfo

<!-- Source EN PDF p.80, block 998 -->

journal par exemple :

<!-- Source EN PDF p.81, block 999 -->

```text
<rk3308:/ #> cat /proc/meminfo
MemTotal: 246832 kB
MemFree: 201800 kB
```

<!-- Source EN PDF p.81, block 1000 -->

64MB est approximativement égal à 66688 Ko

<!-- Source EN PDF p.81, block 1001 -->

128MB est approximativement égal à 133376 Ko

<!-- Source EN PDF p.81, block 1002 -->

256MB est approximativement égal à 266752 Ko

<!-- Source EN PDF p.81, block 1003 -->

512MB est approximativement égal à 533504 Ko

<!-- Source EN PDF p.81, block 1004 -->

En raison de la différence dans la gestion de l'allocation de mémoire système, un léger écart est normal.

<!-- Source EN PDF p.81, block 1005 -->

#### 3.5.2 Essai de fréquence de DDR de la correction RK3308 {#352-rk3308-fix-ddr-frequency-test}

<!-- Source EN PDF p.81, block 1006 -->

Comme 3308 ne supporte pas l'échelle de fréquence DDR, la fréquence définie par le chargeur pendant l'initialisation et ne sera pas modifiée plus tard. Veuillez utiliser le chargeur de fréquence maximum. DDR3 veuillez sélectionner 800MHz chargeur, DDR2 et LPDDR2 s'il vous plaît sélectionner 533MHz chargeur.

<!-- Source EN PDF p.81, block 1007 -->

1\. Faites un test memtester, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.81, block 1008 -->

Tout d’abord, vous devez confirmer si le fichier de test existe ou non :

<!-- Source EN PDF p.81, block 1009 -->

```text
<rk3308:/ #> ls usr/bin/memtester
usr/bin/memtester
```

<!-- Source EN PDF p.81, block 1010 -->

Si le fichier memtester existe, la commande test est la suivante : (Si la capacité totale est 128MB, appliquez 16MB pour le memtester. Habituellement un huitième de la capacité totale.)

<!-- Source EN PDF p.81, block 1011 -->

```text
<rk3308:/ #> memtester 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.81, block 1012 -->

Si le fichier de test n'existe pas, veuillez pousser le fichier memtester_32bit.32bit (ou memtester_64bit.64bit) à travers l'outil ADB vers le répertoire /data/ : (Le système Linux-32 choisit memtester_32bit.32bit, le système Linux-64 choisit memtester_64bit.64bit)

<!-- Source EN PDF p.81, block 1013 -->

Commande système Linux-32 :

<!-- Source EN PDF p.81, block 1014 -->

```text
adb push \*file path*\memtester_32bit.32bit data/memtester
```

<!-- Source EN PDF p.81, block 1015 -->

Commande système Linux-64 :

<!-- Source EN PDF p.81, block 1016 -->

```text
adb push \*file path*\memtester_64bit.64bit data/memtester
```

<!-- Source EN PDF p.81, block 1017 -->

Modifier l'autorisation :

<!-- Source EN PDF p.81, block 1018 -->

```text
<rk3308:/ #> chmod 777 /data/memtester
```

<!-- Source EN PDF p.81, block 1019 -->

Commande de test Memtester comme suit : (Si la capacité totale est 128MB, appliquez 16MB pour le memtester. Habituellement un huitième de la capacité totale.)

<!-- Source EN PDF p.82, block 1020 -->

```text
<rk3308:/ #> /data/memtester 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.82, block 1021 -->

2\. Confirmez le résultat du test.

<!-- Source EN PDF p.82, block 1022 -->

À la fin des tests, vérifiez si la machine fonctionne correctement.

<!-- Source EN PDF p.82, block 1023 -->

Confirmer si le testeur de mémoire signale des erreurs : (Notez que le testeur de mémoire ne s'arrêtera ==pas== automatiquement si une erreur est détectée et que vous devez vérifier toute l'impression.)

<!-- Source EN PDF p.82, block 1024 -->

Si le testeur de mémoire ne trouve aucune erreur, il continuera à imprimer le journal suivant :

<!-- Source EN PDF p.82, block 1025 -->

```text
Loop 1:
  Stuck Address : ok
  Random Value : ok
  Compare XOR : ok
  Compare SUB : ok
  Compare MUL : ok
  Compare DIV : ok
  Compare OR : ok
  Compare AND : ok
  Sequential Increment: ok
  Solid Bits : ok
  Block Sequential : ok
  Checkerboard : ok
  Bit Spread : ok
  Bit Flip : ok
  Walking Ones : ok
  Walking Zeroes : ok
  8-bit Writes : ok
  16-bit Writes : ok
```

<!-- Source EN PDF p.82, block 1026 -->

Si l'erreur se trouve dans le memtester, elle ne s'arrêtera pas automatiquement. Le journal sera imprimé comme suit :

<!-- Source EN PDF p.82, block 1027 -->

```text
Loop 92:
  Stuck Address : ok
  Random Value : FAILURE: 0x37fe0f4190f6b999 != 0x37fe0f4196f6b999 at offset
0x0027a958.
FAILURE: 0x2823d0d6f62a4b01 != 0x2823d0d6f02a4b01 at offset 0x0027a958.
  Compare XOR : FAILURE: 0x4c4f418e764340e8 != 0x4c4f418e704340e8 at offset
0x0027a958.
  Compare SUB : FAILURE: 0x2856fb8ee22bd230 != 0xfe5ee503ee2bd230 at offset
0x0027a958.
  Compare MUL : FAILURE: 0x00000000 != 0x00000001 at offset 0x0027a958.
  Compare DIV : FAILURE: 0xefb2eceaffbf9604 != 0xefb2eceaffbf9605 at offset
0x0027a958.
  Compare OR : FAILURE: 0xcbb2a0e8cfbb8200 != 0xcbb2a0e8cfbb8201 at offset
0x0027a958.
  Compare AND : Sequential Increment: ok
  Solid Bits : ok
  Block Sequential : ok
  Checkerboard : ok
  Bit Spread : ok
  Bit Flip : ok
Walking Ones : ok
Walking Zeroes : ok
8-bit Writes : ok
16-bit Writes : ok
```

<!-- Source EN PDF p.83, block 1029 -->

3\. Faites le test Google stressapptest, la durée du test est supérieure à 12 heures.

<!-- Source EN PDF p.83, block 1030 -->

Tout d’abord, vous devez confirmer si le fichier de test existe ou non :

<!-- Source EN PDF p.83, block 1031 -->

```text
<rk3308:/ #> ls usr/bin/stressapptest
usr/bin/stressapptest
```

<!-- Source EN PDF p.83, block 1032 -->

Si le fichier stressapptest existe, la commande test est la suivante : (Si la capacité totale est 256MB, appliquez 32MB pour stressapptest. Habituellement un huitième de la capacité totale. Le temps de test est contrôlé par le paramètre après -s dont l'uint est de secondes. La commande suivante est test pendant 24 heures.)

<!-- Source EN PDF p.83, block 1033 -->

```text
<rk3308:/ #> stressapptest -s 86400 -i 4 -C 4 -W --stop_on_errors -M 32
```

<!-- Source EN PDF p.83, block 1034 -->

S'il n'y a pas de fichier test, poussez le fichier stressapptest_32bit (ou stressapptest_64bit) à l'aide de l'outil ADB dans le répertoire /data/ : (Le système Linux-32 choisit stressapptest_32bit, le système Linux-64 choisit stressapptest_64bit. )

<!-- Source EN PDF p.83, block 1035 -->

Commande système Linux-32 :

<!-- Source EN PDF p.83, block 1036 -->

```text
adb push \*file path*\stressapptest_32bit data/stressapptest
```

<!-- Source EN PDF p.83, block 1037 -->

Commande système Linux-64 :

<!-- Source EN PDF p.83, block 1038 -->

```text
adb push \*file path*\stressapptest_64bit data/stressapptest
```

<!-- Source EN PDF p.83, block 1039 -->

Modifier l'autorisation :

<!-- Source EN PDF p.83, block 1040 -->

```text
<rk3308:/ #> chmod 777 /data/stressapptest
```

<!-- Source EN PDF p.83, block 1041 -->

Commande de test Stressapptest comme suit : (Si la capacité totale est 256MB, appliquez 32MB pour l'application de stressapptest. Habituellement un huitième de la capacité totale. La commande suivante est la copie de la machine pendant 24 heures.)

<!-- Source EN PDF p.83, block 1042 -->

```text
<rk3308:/ #> /data/stressapptest -s 86400 -i 4 -C 4 -W --stop_on_errors -M 32
```

<!-- Source EN PDF p.83, block 1043 -->

4\. Confirmez le résultat du test.

<!-- Source EN PDF p.83, block 1044 -->

À la fin des tests, veuillez confirmer si la machine fonctionne correctement.

<!-- Source EN PDF p.83, block 1045 -->

La confirmation du résultat du stressapptest est PASS ou FAIL. Le stressapptest imprimera un journal toutes les 10 secondes et le journal affichera le reste de la durée du test. Une fois terminé, le résultat sera imprimé. En cas de réussite, il affichera Statut : PASS. En cas d'échec, il imprimera Statut : FAIL.

<!-- Source EN PDF p.84, block 1046 -->

#### 3.5.3 Essai de suspension RK3308 {#353-rk3308-suspend-test}

<!-- Source EN PDF p.84, block 1047 -->

Le test de suspension nécessite un noyau pour activer la fonction de réveil automatique. Ouvrez le fichier "rk3308. dtsi" et trouvez le noeud de rockchip_suspend, bitwise OR RKPM_TIMEOUT_WAKEUP_EN comme suit:

<!-- Source EN PDF p.84, block 1048 -->

```text
rockchip_suspend: rockchip-suspend {
                ...
                rockchip,wakeup-config = <
                        (0
                        | RKPM_GPIO0_WAKEUP_EN
                        | RKPM_TIMEOUT_WAKEUP_EN
                        )
                >;
        };
```

<!-- Source EN PDF p.84, block 1049 -->

Après avoir compilé le firmware, il est recommandé d'utiliser le script pour le test de suspension. Premièrement, vous devez confirmer si le fichier de test existe ou non :

<!-- Source EN PDF p.84, block 1050 -->

```text
<rk3308:/ #> ls rockchip_test/rockchip_test.sh
rockchip_test/rockchip_test.sh
```

<!-- Source EN PDF p.84, block 1051 -->

Si le fichier de test existe, la commande test est la suivante :

<!-- Source EN PDF p.84, block 1052 -->

```text
<rk3308:/ #> /rockchip_test/rockchip_test.sh
...
please input your test moudle: //the serial console first input 8<enter>, then 1<enter>
8
1
```

<!-- Source EN PDF p.84, block 1053 -->

S'il n'y a pas de fichier test, vous pouvez directement saisir une commande depuis la console série pour suspendre le test. La commande est la suivante :

<!-- Source EN PDF p.84, block 1054 -->

```text
<rk3308:/ #> while true; do echo mem > /sys/power/state; sleep 5; done
```

<!-- Source EN PDF p.84, block 1055 -->

La durée du test est supérieure à 12 heures, puis confirmez si la machine fonctionne correctement.

<!-- Source EN PDF p.84, block 1056 -->

#### 3.5.4 Essai de redémarrage RK3308 {#354-rk3308-reboot-test}

<!-- Source EN PDF p.84, block 1057 -->

Il est recommandé de faire un test de redémarrage par le script 3308. Premièrement, vous devez confirmer si le fichier de test existe ou non :

<!-- Source EN PDF p.84, block 1058 -->

```text
<rk3308:/ #> ls rockchip_test/rockchip_test.sh
rockchip_test/rockchip_test.sh
```

<!-- Source EN PDF p.84, block 1059 -->

Si le fichier de test existe, la commande de redémarrage est la suivante :

<!-- Source EN PDF p.85, block 1060 -->

```text
<rk3308:/ #> /rockchip_test/rockchip_test.sh
...
please input your test moudle: //the serial console input 13<enter>
13
```

<!-- Source EN PDF p.85, block 1061 -->

S'il n'y a pas de fichier de test, transférez le fichier auto_reboot_test.sh dans le répertoire /data/ :

<!-- Source EN PDF p.85, block 1062 -->

```text
adb push \*file path*\auto_reboot_test.sh data/.
```

<!-- Source EN PDF p.85, block 1063 -->

Modifier l'autorisation :

<!-- Source EN PDF p.85, block 1064 -->

```text
<rk3308:/ #> chmod 777 /data/auto_reboot_test.sh
```

<!-- Source EN PDF p.85, block 1065 -->

La commande de redémarrage est la suivante :

<!-- Source EN PDF p.85, block 1066 -->

```text
<rk3308:/ #> /data/auto_reboot_test.sh
```

<!-- Source EN PDF p.85, block 1067 -->

La durée du test est supérieure à 12 heures, puis confirmez si la machine fonctionne correctement.

<!-- Source EN PDF p.86, block 1068 -->

## 4. Chapitre-4 Guide de l'utilisateur pour outil pour les yeux DDR DDR Rockchip {#4-chapter-4-rockchip-ddr-dq-eye-tool-user-guide}

<!-- Source EN PDF p.86, block 1069 -->

### 4.1 Scanner l'œil 2D {#41-scan-2d-eye}

<!-- Source EN PDF p.86, block 1070 -->

#### 4.1.1 Plateformes disponibles {#411-available-platforms}

<!-- Source EN PDF p.86, block 1071 -->

RK3528, RK3562, RK3566, RK3568, RK3588，RK3576

<!-- Source EN PDF p.86, block 1072 -->

#### 4.1.2 Comment utiliser {#412-how-to-use}

<!-- Source EN PDF p.86, block 1073 -->

Le chargeur doit être fusionné avec le bin ddr eye_scan, qui a "eyescan" dans le nom du répertoire rkbin/bin/rkxx (même que le répertoire ddr bin ordinaire), comme rkbin/bin/rk35/rk3568_ddr_1560MHz_eyescan_v1.16.bin. Pour plus de détails sur la façon de fusionner le chargeur, voir la section "Guide du développeur DDR".

<!-- Source EN PDF p.86, block 1074 -->

Si vous avez besoin de ddrbin avec d'autres fréquences, veuillez utiliser rkbin/tools/ddrbin_tool pour modifier la fréquence de la bin ddr eye_scan, puis fusionner le chargeur. Pour plus de détails sur la façon d'utiliser ddrbin_tool, voir rkbin/tools/ddrbin_tool_user_guide.txt.

<!-- Source EN PDF p.86, block 1075 -->

Entrez en mode maskrom et téléchargez le chargeur via RKDevTool. Le résultat sera sorti via le port série. Le chargeur s'arrêtera automatiquement après avoir analysé l'œil DDR 2D, donc l'outil affichera un échec.

<!-- Source EN PDF p.86, block 1076 -->

![Figure technique source — PDF 86](/docs/rockchip-ddr/assets/en-p86-figure1.webp)

<!-- Source EN PDF p.86, block 1077 -->

Le chargeur serait téléchargé avec succès en mode chargeur. Ainsi, il scannera l'œil 2D, puis s'arrêtera à chaque démarrage, et le résultat sera également émis via le port série. Le démarrage ne peut pas entrer dans le système normalement, veuillez entrer en mode maskrom pour télécharger le chargeur normal à récupérer.

<!-- Source EN PDF p.87, block 1078 -->

##### 4.1.2.1 Analyse des résultats {#4121-result-analysis}

<!-- Source EN PDF p.87, block 1079 -->

Le délai de chaque étape est imprimé au début du journal oculaire 2D, l'unité est fs (0,001ps). Par exemple, « Unité : 1 913 fs » dans la première ligne de la figure ci-dessous signifie que chaque pas est de 1,913 ps.

<!-- Source EN PDF p.87, block 1080 -->

La deuxième ligne « marge : rx : 22-8, tx : 26-32 », ce qui signifie que la marge de temps de configuration/maintien dans le sens de lecture nécessite au moins 22 étapes/8 étapes respectivement. La marge de temps de configuration/maintien dans le sens d'écriture nécessite au moins 26 étapes/32 étapes respectivement. Cette valeur a été convertie de ps en unité de pas sur le diagramme de l'œil logiciel en fonction de la fréquence. Comme le montre la figure ci-dessous, le temps minimum de configuration et de maintien requis du signal rx est encerclé sur le diagramme de l'œil rx dq0 avec '\|' selon le temps de configuration 22 étapes, le temps de maintien 8 étapes. Le '[33 ~ -1 ~-35]' sur le côté droit signifie que le temps de configuration comporte 33 étapes et que le temps de maintien comporte 35 étapes sous cette vref. Cela montre que par rapport à la marge minimale de 22 pas/8 pas requise par rx, le temps de configuration a une marge supplémentaire de 33-22 = 11 pas, et le temps de maintien a une marge supplémentaire de 35-8 = 27 pas.

<!-- Source EN PDF p.87, block 1081 -->

![Chiffre technique source — PDF 87](/docs/rockchip-ddr/assets/en-p87-figure1.webp)

<!-- Source EN PDF p.87, block 1082 -->

La figure ci-dessus montre un seul résultat oculaire DQ.

<!-- Source EN PDF p.87, block 1083 -->

A gauche, « vref » correspond à la largeur de l'œil à cette tension de référence. Le « `*` » avant « vref » indique que la largeur de l'œil la plus large se trouve à cette tension de référence, et le « + » est la tension de référence utilisée par le micrologiciel actuel. La valeur « vref » n'est pas exacte, la valeur interne réelle sera la valeur disponible la plus proche de cette valeur, par exemple 30,4 % dans la figure ci-dessus, la valeur interne réelle disponible est de 30,2 %, puis la valeur efficace réelle est de 30,2 %.

<!-- Source EN PDF p.87, block 1084 -->

Au milieu, "-" est un point de phase invalide. "" est un point de phase valide. "+" est le point d'échantillonnage par défaut. Le '\|' La plage est la plage de marge minimale requise pour le temps de configuration/de maintien réel. '+' à l'extrême gauche '' est la marge de temps de configuration du signal, et '+' à l'extrême droite '`*`' est la marge de temps de maintien du signal. Lorsque le diagramme de l'œil valide est enfoncé jusqu'au point situé dans le '\|' plage, il sera remplacé par « o ». L'apparition d'un « o » indique que la marge du signal est insuffisante. Comme indiqué ci-dessous :

> Typographie source : le PDF lui-même comporte deux marqueurs vides entre guillemets dans ce paragraphe. La dernière phrase utilise `*` et le paragraphe chinois correspondant utilise également `*`. La traduction russe lit ces deux marqueurs comme `*` avec cette attribution éditoriale explicite ; vérifier par rapport à la sortie de l'outil.

<!-- Source EN PDF p.88, block 1085 -->

![Chiffre technique source — PDF 88](/docs/rockchip-ddr/assets/en-p88-figure1.webp)

<!-- Source EN PDF p.88, block 1086 -->

À droite, les données dans "[]" de gauche à droite sont la limite de largeur de l'œil gauche, la valeur médiane, la limite de largeur de l'œil droit et la largeur totale de l'œil.

<!-- Source EN PDF p.88, block 1087 -->

![Chiffre technique source — PDF 88](/docs/rockchip-ddr/assets/en-p88-figure2.webp)

<!-- Source EN PDF p.88, block 1088 -->

La figure ci-dessus montre les résultats oculaires pour tous les DQ fusionnés.

<!-- Source EN PDF p.89, block 1089 -->

![Chiffre technique source — PDF 89](/docs/rockchip-ddr/assets/en-p89-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

| cs0 RD | Champ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| oeil maximum | à gauche | -42 | -42 | -44 | -46 | -39 | -44 | -44 | -39 | -45 | -44 | -47 | -44 | -46 | -47 | -44 | -49 |
| oeil maximum | milieu | 0 | 0 | -2 | -4 | 1 | -2 | -3 | 0 | 3 | 3 | 0 | 3 | 3 | 1 | 2 | -1 |
| oeil maximum | à droite | 41 | 43 | 39 | 38 | 42 | 40 | 38 | 40 | 51 | 51 | 48 | 51 | 52 | 50 | 49 | 47 |
| oeil maximum | gamme | 83 | 85 | 83 | 84 | 81 | 84 | 82 | 79 | 96 | 95 | 95 | 95 | 98 | 97 | 93 | 96 |
| oeil actuel | à gauche | -39 | -44 | -44 | -43 | -39 | -44 | -41 | -39 | -44 | -43 | -45 | -41 | -45 | -46 | -40 | -47 |
| oeil actuel | milieu | 0 | -1 | -2 | -1 | 1 | -2 | 0 | 0 | 3 | 4 | 1 | 5 | 3 | 2 | 6 | 0 |
| oeil actuel | à droite | 38 | 41 | 39 | 40 | 41 | 40 | 40 | 40 | 51 | 52 | 48 | 52 | 52 | 51 | 52 | 48 |
| oeil actuel | gamme | 77 | 85 | 83 | 83 | 80 | 84 | 81 | 79 | 95 | 95 | 93 | 93 | 97 | 97 | 92 | 95 |

<!-- Source EN PDF p.89, block 1090 -->

Pour vérifier tous les résultats d’un seul œil DQ, la figure ci-dessus résume tous les résultats d’un seul œil DQ.

<!-- Source EN PDF p.89, block 1091 -->

"max eye" indique la limite de largeur de l'œil gauche, la valeur médiane, la limite de largeur de l'oeil droit et la largeur totale de l'œil de la largeur la plus large (le vref marqué par "+") de tous les DQ. De gauche à droite sont des valeurs de DQ0, DQ1...

<!-- Source EN PDF p.89, block 1092 -->

"oeil actuel" répertorie les résultats de largeur de l'œil du vref actuellement utilisé (le vref marqué par "`*`"). Format d'impression similaire à "max eye".

> Conflit de source : le paragraphe précédent attribue * à la Vref de largeur maximale et + à la Vref actuelle, tandis que l'explication max/current ici inverse ces symboles. Les deux déclarations sont conservées ; vérifiez la version et la sortie réelles de l’outil.

<!-- Source EN PDF p.89, block 1093 -->

Résultat final : « tous les résultats : réussite » sera imprimé à la fin du journal du diagramme oculaire, indiquant que toutes les marges dq répondent aux exigences, sinon « tous les résultats : erreur » sera imprimé.

<!-- Source EN PDF p.89, block 1094 -->

### 4.2 Scanner un œil 1D {#42-scan-1d-eye}

<!-- Source EN PDF p.89, block 1095 -->

Veuillez d'abord analyser l'œil 2D pour les plates-formes prenant en charge l'œil 2D, car la dimension vref est ajoutée. L’œil 1D est utilisé sauf exigences particulières.

<!-- Source EN PDF p.89, block 1096 -->

#### 4.2.1 Plateformes disponibles {#421-available-platforms}

<!-- Source EN PDF p.89, block 1097 -->

RV1109, RV1126, RK3566, RK3568, RK3528, RK3562

<!-- Source EN PDF p.89, block 1098 -->

#### 4.2.2 Comment utiliser {#422-how-to-use}

<!-- Source EN PDF p.89, block 1099 -->

##### 4.2.2.1 Préparation préliminaire {#4221-preliminary-preparation}

<!-- Source EN PDF p.89, block 1100 -->

1\. Vérifiez la version de la banque DDR (RV1126 a besoin de V1.09 ou plus, RK3568/RK3566 a besoin de V1.07 ou plus). Si la version est trop basse, veuillez mettre à jour le projet rkbin.

<!-- Source EN PDF p.89, block 1101 -->

2\. Avant de compiler le projet U-Boot, ouvrez menuconfig sous le répertoire racine du projet, entrez "Interface de ligne de commande", configurez "Activer l'outil de test ddr" et enregistrez la configuration de compilation (l'outil Rockchip DDR DQ eye est intégré dans DDR Test Tool).

<!-- Source EN PDF p.90, block 1102 -->

![Chiffre technique source — PDF 90](/docs/rockchip-ddr/assets/en-p90-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

```text
[ ] Enable memtester for ddr
[*] Enable ddr test tool
    Misc commands --->
```

<!-- Source EN PDF p.90, block 1103 -->

3\. Compilez le projet U-Boot et téléchargez Loader et uboot (veuillez vous référer au chapitre correspondant dans le document UBOOT pour plus de détails).

<!-- Source EN PDF p.90, block 1104 -->

4\. Connectez le port série de la carte à tester sur l'ordinateur hôte, assurez-vous que la carte et l'ordinateur hôte peuvent communiquer normalement par le port série. Lorsque la carte est allumée, l'ordinateur hôte presse Ctrl + C pendant longtemps pour faire le séjour de la carte à U-Boot ("`<INTERRUPT>`" indique que la carte est restée à U-Boot).

<!-- Source EN PDF p.90, block 1105 -->

![Chiffre technique source — PDF 90](/docs/rockchip-ddr/assets/en-p90-figure2.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

```text
hclk_top 150000 KHz
pclk_top 100000 KHz
aclk_perimid 300000 KHz
hclk_perimid 150000 KHz
pclk_pmu 100000 KHz
Net: eth0: ethernet@fe010000
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.90, block 1106 -->

##### 4.2.2.2 Afficher l'œil de lecture et d'écriture DDR DQ dans U-Boot {#4222-view-ddr-dq-read-and-write-eye-in-u-boot}

<!-- Source EN PDF p.90, block 1107 -->

Entrez la commande dans U-Boot

<!-- Source EN PDF p.90, block 1108 -->

```text
ddr_dq_eye <DDR frequency in MHz>
```

<!-- Source EN PDF p.90, block 1109 -->

Le paramètre `<DDR frequency in MHz>` spécifie la fréquence d'horloge DDR à laquelle vous voulez afficher l'œil DQ, en MHz, et par défaut à la plus haute fréquence lorsque vous laissez en blanc.

<!-- Source EN PDF p.90, block 1110 -->

Exemple : affichez l'œil DQ lorsque la fréquence d'horloge DDR est 1056MHz, entrez la commande

<!-- Source EN PDF p.90, block 1111 -->

```text
ddr_dq_eye 1056
```

<!-- Source EN PDF p.90, block 1112 -->

Exemple : affichez l'œil DQ de la DDR à la fréquence d'horloge la plus élevée, entrez la commande

<!-- Source EN PDF p.90, block 1113 -->

```text
ddr_dq_eye
```

<!-- Source EN PDF p.91, block 1114 -->

##### 4.2.2.3 Analyse des résultats {#4223-result-analysis}

<!-- Source EN PDF p.91, block 1115 -->

![Chiffre technique source — PDF 91](/docs/rockchip-ddr/assets/en-p91-figure1.webp)

<!-- Source EN PDF p.91, block 1116 -->

![Chiffre technique source — PDF 91](/docs/rockchip-ddr/assets/en-p91-figure2.webp)

<!-- Source EN PDF p.91, block 1117 -->

L'outil affiche d'abord la version de l'outil, le type de DDR et la fréquence.

<!-- Source EN PDF p.92, block 1118 -->

L'outil affiche l'oeil de lecture et l'oeil d'écriture de chaque CS

<!-- Source EN PDF p.92, block 1119 -->

Dans le diagramme de l'œil, la position de la marque "-" est située à l'extérieur de l'œil, la position de la marque "`*`" est située à l'intérieur de l'œil et la position de "\|" la marque est le point d'échantillonnage

<!-- Source EN PDF p.92, block 1120 -->

À droite, la marge gauche et la marge droite (Margin_L, Margin_R), la position de l'échantillon, la largeur des yeux sont affichées. Les crochets marquent la largeur des yeux qui ne respecte pas la limite minimale de largeur des yeux (comme indiqué dans la figure lire l'œil DQ0)

<!-- Source EN PDF p.92, block 1121 -->

L'outil affiche la largeur minimale de l'œil pour l'œil de lecture et l'œil d'écriture à la fin, ainsi que la limite minimale de largeur de l'œil (sélectionnez une fréquence similaire)

<!-- Source EN PDF p.92, block 1122 -->

#### 4.2.3 Limite minimale de largeur des yeux DDR DQ {#423-ddr-dq-min-eye-width-limit}

<!-- Source EN PDF p.92, block 1123 -->

Basé sur les tests DEMO et l'expérience de projet connexe, ce document limite la largeur minimale des yeux de lecture et d'écriture du DDR DQ. Si la largeur minimale des yeux en lecture ou en écriture ne respecte pas cette limite, le fonctionnement du DDR peut être instable.

<!-- Source EN PDF p.92, block 1124 -->

Le respect de la limite minimale de largeur des yeux du DDR DQ ne peut qu'indiquer que la largeur des yeux du DDR DQ est relativement fiable dans la conception actuelle. Toutefois, cela ne signifie pas qu’il ne doit pas y avoir d’autres problèmes dans la conception du DDR. Veuillez effectuer des tests de fiabilité supplémentaires en fonction des exigences d'utilisation réelles.

<!-- Source EN PDF p.92, block 1125 -->

##### 4.2.3.1 RV1126 {#4231-rv1126}

<!-- Source EN PDF p.92, block 1126 -->

| Type DDR | Fréquence DDR CLK | Limite minimale de largeur des yeux de lecture | Limite minimale de largeur des yeux en écriture |
|---|---|---|---|
| LPDDR4 | 1056MHz | 12 | 13 |
| LPDDR4 | 924MHz | 15 | 15 |
| DDR4 | 1056MHz | 13 | 9 |
| DDR4 | 924MHz | 15 | 11 |
| LPDDR3 | 1056MHz | 15 | 13 |
| LPDDR3 | 924MHz | 16 | 15 |
| DDR3 | 1056MHz | 14 | 14 |
| DDR3 | 924MHz | 17 | 17 |

<!-- Source EN PDF p.93, block 1127 -->

##### 4.2.3.2 RK3568/RK3566 {#4232-rk3568rk3566}

<!-- Source EN PDF p.93, block 1128 -->

| Type DDR | Fréquence DDR CLK | Limite minimale de largeur des yeux de lecture | Limite minimale de largeur des yeux en écriture |
|---|---|---|---|
| LPDDR4 | 1560MHz | 25 | 24 |
| LPDDR4 | 1184MHz | 30 | 29 |
| DDR4 | 1560MHz | 30 | 22 |
| DDR4 | 1184MHz | 32 | 26 |
| LPDDR3 | 1184MHz | 34 | 25 |
| LPDDR3 | 1056MHz | 39 | 28 |
| DDR3 | 1184MHz | 32 | 31 |
| DDR3 | 1056MHz | 39 | 34 |

<!-- Source EN PDF p.94, block 1129 -->

## 5. Chapitre-5 Guide d'utilisation de l'outil de bande passante pour puces de roche DDR {#5-chapter-5-rockchip-ddr-bandwidth-tool-usage-guide}

<!-- Source EN PDF p.94, block 1130 -->

### 5.1 Explication de la terminologie {#51-terminology-explanation}

<!-- Source EN PDF p.94, block 1131 -->

Les principaux termes impliqués dans ce document sont expliqués comme suit :

<!-- Source EN PDF p.94, block 1132 -->

surveiller : une fonction qui surveille et collecte des statistiques sur diverses commandes DDR.

<!-- Source EN PDF p.94, block 1133 -->

### 5.2 Acquisition d'outils {#52-tool-acquisition}

<!-- Source EN PDF p.94, block 1134 -->

```text
https://redmine.rock-chips.com/documents/49 -> DDR Related Materials_VerX.XX.7z -> Tools ->DDR Bandwidth Tool
```

<!-- Source EN PDF p.94, block 1135 -->

### 5.3 Prise en charge de la plateforme {#53-platform-support}

<!-- Source EN PDF p.94, block 1136 -->

Vous pouvez obtenir les plates-formes prises en charge via la commande suivante :

<!-- Source EN PDF p.94, block 1137 -->

```text
# rk-msch-probe_vx.xx -h
```

<!-- Source EN PDF p.94, block 1138 -->

Les informations suivantes seront imprimées (veuillez vérifier la version de l'outil pour les plates-formes spécifiques prises en charge) :

<!-- Source EN PDF p.94, block 1139 -->

```text
Usage: [-c chip_name -d msecs -f freq -h help]
-c <chip_name>:
'rk312x' include rk3126,rk3128 and px3se
'rk322x' include rk3128h,rk3228a,rk3228b and rk3229
...
[option] -d <msecs>: Sets the sampling interval in milliseconds.
[option] -f <freq>: Specifies the mean current DDR frequency in MHz.
[option] -h: Displays help information.
```

<!-- Source EN PDF p.94, block 1140 -->

### 5.4 Description des paramètres {#54-parameter-description}

<!-- Source EN PDF p.94, block 1141 -->

L'outil de test de bande passante DDR (rk_msch_probe_vx.xx) prend en charge les paramètres suivants:

<!-- Source EN PDF p.94, block 1142 -->

-c : nom de la puce. Après avoir confirmé que la plate-forme actuelle est prise en charge, entrez le nom de la puce, par exemple rk3326.

<!-- Source EN PDF p.94, block 1143 -->

-d : intervalle de temps de surveillance, en ms, facultatif. Si non spécifié, la valeur par défaut est 1000ms.

<!-- Source EN PDF p.94, block 1144 -->

-f : La fréquence DDR actuelle, en MHz, facultatif. Pendant chaque segment de temps de surveillance, l'outil tentera d'obtenir la fréquence DDR. En cas d'échec, vous devez saisir la fréquence DDR actuelle.

<!-- Source EN PDF p.94, block 1145 -->

Notez que vous devez d'abord définir une fréquence DDR fixe, sinon la fréquence DDR peut changer.

<!-- Source EN PDF p.95, block 1146 -->

-t test_loop : Spécifiez le nombre de boucles de test, après quoi l'outil sortira. Par défaut, il fonctionne indéfiniment.

<!-- Source EN PDF p.95, block 1147 -->

-h : Aide.

<!-- Source EN PDF p.95, block 1148 -->

### 5.5 Conditions d'utilisation {#55-usage-conditions}

<!-- Source EN PDF p.95, block 1149 -->

Le gouverneur devfreq pour DMC ne peut pas être 'dmc_ondemand'. Il est recommandé de passer à «userspace» en exécutant la commande suivante:

<!-- Source EN PDF p.95, block 1150 -->

```text
# echo userspace > /sys/class/devfreq/dmc/governor
```

<!-- Source EN PDF p.95, block 1151 -->

Définissez ensuite une fréquence DDR fixe, par exemple, définissez la fréquence DDR sur 780MHz :

<!-- Source EN PDF p.95, block 1152 -->

```text
# echo 780000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

<!-- Source EN PDF p.95, block 1153 -->

Si le résultat suivant apparaît pendant le test de l'outil, cela signifie que les conditions d'utilisation ci-dessus ne sont pas remplies :

<!-- Source EN PDF p.95, block 1154 -->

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

<!-- Source EN PDF p.95, block 1155 -->

### 5.6 Explication des sorties {#56-output-explanation}

<!-- Source EN PDF p.95, block 1156 -->

L'exécution de rk_msch_probe_vx.xx permettra de surveiller et d'imprimer la bande passante et l'utilisation du DDR.

<!-- Source EN PDF p.95, block 1157 -->

Le résultat pour les plates-formes générales est le suivant :

<!-- Source EN PDF p.95, block 1158 -->

```text
V1.06_20200629
ddr freq: 928Mhz
CH0:
ddr monitor statistics:
ddr load = 3251.23MB/s(43.76%) [RD:1859.93MB/s(25.03%), WR:1391.30MB/s(18.72%), ACT(access :
active): 3.34, srex:0.54%, pdex:1.27%, clkstp:0.00%, lp:1.81%]
```

<!-- Source EN PDF p.95, block 1159 -->

La sortie pour RK3588 est la suivante:

<!-- Source EN PDF p.96, block 1160 -->

```text
ddr freq: 2133Mhz
===========ALL=============CH0===============CH1==============CH2===============CH3========
LOAD: 4.51MB/s(0.03%), 1.23MB/s(0.04%), 1.13MB/s(0.03%), 1.16MB/s(0.04%),
 1.00MB/s(0.03%)
RD: 2.57MB/s(0.02%), 0.74MB/s(0.02%), 0.65MB/s(0.02%), 0.67MB/s(0.02%),
 0.51MB/s(0.02%)
WR: 1.94MB/s(0.01%), 0.49MB/s(0.02%), 0.48MB/s(0.01%), 0.49MB/s(0.02%),
 0.48MB/s(0.01%)
===========================================================================================
```

<!-- Source EN PDF p.96, block 1161 -->

Explication des statistiques :

<!-- Source EN PDF p.96, block 1162 -->

| Sortie | Explication |
|---|---|
| ALL | Statistiques de bande passante totale pour tous les canaux. |
| CHx | Statistiques de bande passante pour le canal DDR x. |
| DOLLATURE (max., min, avg) | Pour toutes les banques de DDR, la bande passante et la charge maximale, minimale et moyenne enregistrées lors de l'exécution de cet outil. |
| charger/CHARGER | Pour toutes les banques DDR, la bande passante et la charge de ce canal. |
| RD | Pour toutes les banques DDR, la bande passante et le pourcentage de lecture DDR. |
| WR | Pour toutes les banques DDR, la bande passante et le pourcentage d'écriture DDR. |
| PRE | Pour toutes les banques de DDR, le pourcentage de commandes précharge sur le nombre total de commandes. Les commandes précharge et active apparaissent en paires, et il n'y a pas de statistiques matérielles réelles, donc le résultat des statistiques de commande active est utilisé directement. |
| ACT(accès : actif) | Pour toutes les banques de DDR, le nombre moyen de lectures/écritures après chaque commande active de DDR. Plus la valeur est élevée, plus l'accès à l'adresse de DDR est consécutif, ce qui est préférable. |
| srex | Pourcentage de temps pendant lequel le DDR est en état d'auto-actualisation. |
| pdex | Pourcentage de temps pendant lequel le DDR est hors tension. |
| clkstp | Le pourcentage de temps pendant lequel le DDR est en état d'arrêt d'horloge. |
| srpdex | Pourcentage de temps pendant lequel le DDR est en état de mise hors tension d'auto-actualisation. |
| dsmex | Pourcentage de temps pendant lequel le DDR est en mode veille profonde. |
| L'EFFET DE LA POISSANCE | Le pourcentage de temps que le DDR est en état de faible puissance (le niveau de faible puissance comprend l'auto-réfrigération, la baisse de puissance, l'arrêt d'horloge, etc.). |

<!-- Source EN PDF p.97, block 1163 -->

### 5.7 FAQ {#57-faq}

<!-- Source EN PDF p.97, block 1164 -->

1）En cas de sortie anormale indiquant que "/dev/mem" n'existe pas pendant l'utilisation, la sortie sera :

<!-- Source EN PDF p.97, block 1165 -->

```text
rk3568:/ # rk-msch-probe_vx.xx -c rk356x
open /dev/mem error: No such file or directory
```

<!-- Source EN PDF p.97, block 1166 -->

Cette erreur se produit parce que l'option CONFIG_DEVMEM est désactivée dans la configuration du noyau, empêchant l'outil d'accéder aux registres de l'appareil.

<!-- Source EN PDF p.97, block 1167 -->

Solution 1: Dans le noyau, ajouter CONFIG_DEVMEM=y au fichier de configuration correspondant, comme android-11.config, et recompiler le firmware.

<!-- Source EN PDF p.97, block 1168 -->

Solution 2 : dans le noyau, exécutez make menuconfig , recherchez DEVMEM , activez-le et recompilez le noyau (veillez à ne pas écraser la configuration).

<!-- Source EN PDF p.97, block 1169 -->

```text
Symbol: DEVMEM [=y]
Type : bool
Prompt: /dev/mem virtual device support
Location:
    -> Device Drivers
(1) -> Character devices
  Defined at drivers/char/Kconfig:10
...
[*] /dev/mem virtual device support
...
```

<!-- Source EN PDF p.98, block 1170 -->

## 6. Chapitre-6 Guide de l'utilisateur pour la puce à roche DDR_UserTool (outil d'inspection de soudage à disque dur) {#6-chapter-6-rockchip-ddr_usertool-ddr-soldering-inspection-tool-user-guide}

<!-- Source EN PDF p.98, block 1171 -->

### 6.1 Aperçu {#61-overview}

<!-- Source EN PDF p.98, block 1172 -->

DDR_UserTool est un outil pour l'inspection de soudure DDR.

<!-- Source EN PDF p.98, block 1173 -->

Cet outil est disponible sur https://redmine.rock-chips.com/documents/49, DDR相关资料_Verx.xx.7z->工具- >DDR_UserTool_vx.xx.

<!-- Source EN PDF p.98, block 1174 -->

Le numéro de version de DDR_UserTool peut rester longtemps inchangé, mais les fichiers de configuration interne peuvent être mis à jour pour des raisons telles que la prise en charge de nouvelles plateformes. Par conséquent, pour chaque nouveau projet, il est nécessaire d'obtenir la dernière version de DDR_UserTool de Redmine.

<!-- Source EN PDF p.98, block 1175 -->

### 6.2 Étapes du test {#62-testing-steps}

<!-- Source EN PDF p.98, block 1176 -->

#### 6.2.1 Configurer DDR_UserTool en version anglaise {#621-configure-ddr_usertool-to-english-version}

<!-- Source EN PDF p.98, block 1177 -->

Ouvrez resource/config.ini, changez "Selecté=1" en "Selecté=2" pour définir la langue en anglais.

<!-- Source EN PDF p.98, block 1178 -->

![Chiffre technique source — PDF 98](/docs/rockchip-ddr/assets/en-p98-figure1.webp)

<!-- Source EN PDF p.99, block 1179 -->

![Chiffre technique source — PDF 99](/docs/rockchip-ddr/assets/en-p99-figure1.webp)

Transcription de capture d'écran modifiable (champs et valeurs d'origine) :

```text
[Language]
Kinds=2
Selected=2
LangPath=Language\
Lang1File=Chinese.ini
Lang1FontName=宋体
Lang1FontSize=9
Lang1Tag=CHN
Lang1CHNTitle=中文
Lang1ENGTitle=Chinese
Lang2File=English.ini
Lang2FontName=Arial
Lang2FontSize=9
Lang2Tag=ENG
Lang2CHNTitle=英文
Lang2ENGTitle=English
[System]
```

<!-- Source EN PDF p.99, block 1180 -->

#### 6.2.2 Ouvrir DDR_UserTool.exe {#622-open-ddr_usertoolexe}

<!-- Source EN PDF p.99, block 1181 -->

Remarque : Pour Windows 7, cliquez avec le bouton droit et sélectionnez « Exécuter en tant qu'administrateur ».

<!-- Source EN PDF p.100, block 1182 -->

#### 6.2.3 Sélectionnez le fichier test {#623-select-testfile}

<!-- Source EN PDF p.100, block 1183 -->

![Chiffre technique source — PDF 100](/docs/rockchip-ddr/assets/en-p100-figure1.webp)

<!-- Source EN PDF p.100, block 1184 -->

Le TestFile se trouve dans le dossier "TestFile" sous le répertoire de l'outil, avec l'extension de fichier .cfg. Veuillez sélectionner le fichier de test correspondant en fonction de la plate-forme cible et des informations sur la capacité DDR.

<!-- Source EN PDF p.100, block 1185 -->

Veuillez noter :

<!-- Source EN PDF p.100, block 1186 -->

Les puces DDR4 x16 DDP (Dual Die Package) doivent être traitées comme deux puces x8. Exemple : Si la machine est à l'origine "4GB DDR4(1CS x 2pcs x 1Gb×16bit)", mais utilise des puces DDR4 x16 DDP, le fichier de test correspondant à "4GB DDR4(1CS x 4pcs x 1Gb×8bit)" doit être sélectionné. Pour savoir comment identifier les puces DDP DDR4 x16, reportez-vous à la section « Comment identifier les puces DDP DDR4 x16 ».

<!-- Source EN PDF p.100, block 1187 -->

Les fichiers de test pour LPDDR4 et LPDDR4X ne sont pas interchangeables.

<!-- Source EN PDF p.100, block 1188 -->

Pour DDR3L, utilisez le fichier test correspondant à DDR3.

<!-- Source EN PDF p.100, block 1189 -->

#### 6.2.4 Signer le fichier de test {#624-sign-testfile}

<!-- Source EN PDF p.100, block 1190 -->

Cette étape s'applique uniquement aux machines à démarrage sécurisé. Les machines sans démarrage sécurisé ignorent cette étape.

<!-- Source EN PDF p.101, block 1191 -->

![Chiffre technique source — PDF 101](/docs/rockchip-ddr/assets/en-p101-figure1.webp)

<!-- Source EN PDF p.101, block 1192 -->

Signez le TestFile avec SecureBootTool pour tester les machines de démarrage sécurisé, SecureBootTool est également disponible à l'adresse suivante: ht tps://redmine.rock-chips.com/documents/49. Après avoir configuré les options Chip, Key et autres, cliquez sur "Sign DDR File" pour signer le TestFile. Veuillez consulter SecureBootTool_UserManual pour plus de détails.

<!-- Source EN PDF p.101, block 1193 -->

#### 6.2.5 Mettre la machine cible en état de test {#625-put-the-target-machine-into-test-state}

<!-- Source EN PDF p.101, block 1194 -->

Connectez le port OTG de la machine cible. Si possible, il est également recommandé de connecter le port série.

<!-- Source EN PDF p.101, block 1195 -->

Il existe plusieurs méthodes pour mettre la machine cible en état de test :

<!-- Source EN PDF p.101, block 1196 -->

Machines qui n’ont été programmées avec aucun firmware

<!-- Source EN PDF p.101, block 1197 -->

Ces machines sont intrinsèquement dans l’état Maskrom et peuvent être testées directement.

<!-- Source EN PDF p.101, block 1198 -->

Mettez la machine en état Maskrom

<!-- Source EN PDF p.101, block 1199 -->

Court-circuitez le CLK et le GND du périphérique de stockage lors de la mise sous tension pour mettre la machine en état Maskrom. Pour les broches spécifiques à court-circuiter, reportez-vous au schéma publié par RK. Généralement, il existe des boutons ou TP réservés pour accéder au mode Maskrom.

<!-- Source EN PDF p.101, block 1200 -->

Mettez la machine en mode chargeur

<!-- Source EN PDF p.101, block 1201 -->

Une fois que la machine cible est entrée dans l'état de test, l'outil affichera « Un périphérique trouvé »

<!-- Source EN PDF p.102, block 1202 -->

![Chiffre technique source — PDF 102](/docs/rockchip-ddr/assets/en-p102-figure1.webp)

<!-- Source EN PDF p.102, block 1203 -->

#### 6.2.6 Démarrer les tests {#626-start-testing}

<!-- Source EN PDF p.102, block 1204 -->

![Chiffre technique source — PDF 102](/docs/rockchip-ddr/assets/en-p102-figure2.webp)

<!-- Source EN PDF p.103, block 1205 -->

Cliquez sur "Démarrer le test". La barre de progression commencera à défiler et le journal de test sera affiché de manière synchrone sur l'interface de l'outil. Le test prend généralement moins de 2 minutes.

<!-- Source EN PDF p.103, block 1206 -->

Si « AutoTest » est sélectionné, le test sera automatiquement effectué lorsqu'un appareil est connecté.

<!-- Source EN PDF p.103, block 1207 -->

#### 6.2.7 Obtenir les résultats des tests {#627-obtain-test-results}

<!-- Source EN PDF p.103, block 1208 -->

##### 6.2.7.1 Réussite du test {#6271-test-pass}

<!-- Source EN PDF p.103, block 1209 -->

![Chiffre technique source — PDF 103](/docs/rockchip-ddr/assets/en-p103-figure1.webp)

<!-- Source EN PDF p.103, block 1210 -->

##### 6.2.7.2 ÉCHEC du test {#6272-test-fail}

<!-- Source EN PDF p.103, block 1211 -->

Sur la base des messages d'erreur imprimés par l'outil, ressoudez les puces DDR et le SoC défectueux. Reportez-vous à la section « Correspondance entre les messages d'erreur et les lignes de signal matérielles réelles » pour identifier les lignes de signal défectueuses spécifiques.

<!-- Source EN PDF p.103, block 1212 -->

Pour les machines qui échouent aux tests, un nouveau test est obligatoire après la réparation et doit se poursuivre jusqu'à ce qu'elles réussissent les tests.

<!-- Source EN PDF p.104, block 1213 -->

![Chiffre technique source — PDF 104](/docs/rockchip-ddr/assets/en-p104-figure1.webp)

<!-- Source EN PDF p.104, block 1214 -->

##### 6.2.7.3 Test interrompu {#6273-test-interrupted}

<!-- Source EN PDF p.104, block 1215 -->

![Chiffre technique source — PDF 104](/docs/rockchip-ddr/assets/en-p104-figure2.webp)

<!-- Source EN PDF p.105, block 1216 -->

Reportez-vous à la section « Raisons de l'interruption du test » pour le dépannage.

<!-- Source EN PDF p.105, block 1217 -->

### 6.3 FAQ {#63-faq}

<!-- Source EN PDF p.105, block 1218 -->

#### 6.3.1 Est-ce que DDR_UserTool peut tester la stabilité DDR? {#631-can-ddr_usertool-test-ddr-stability}

<!-- Source EN PDF p.105, block 1219 -->

Non! DDR_UserTool fournit actuellement seulement la fonctionnalité d'inspection de soudure DDR. Pour les essais de stabilité DDR, veuillez consulter la section « Processus de vérification DDR » dans ce document.

<!-- Source EN PDF p.105, block 1220 -->

#### 6.3.2 Est-ce que DDR_UserTool peut détecter des problèmes de soudure pour toutes les broches? {#632-can-ddr_usertool-detect-soldering-issues-for-all-pins}

<!-- Source EN PDF p.105, block 1221 -->

Non! DDR_UserTool fournit une solution rapide et pratique d'inspection de soudure DDR par le biais de logiciels, mais le logiciel a des limites et ne peut pas détecter toutes les broches liées au DDR, ni ne peut détecter les broches d'autres modules.

<!-- Source EN PDF p.105, block 1222 -->

Généralement, des problèmes de soudure pour la DDR DQ et la plupart des broches CA peuvent être détectés. Les problèmes de soudure des broches d'alimentation et des broches CKE et ODT ne peuvent pas être détectés.

<!-- Source EN PDF p.105, block 1223 -->

#### 6.3.3 Comment identifier les puces DDR4 x16 DDP {#633-how-to-identify-ddr4-x16-ddp-chips}

<!-- Source EN PDF p.105, block 1224 -->

1\. Vérifiez le schéma. Si la broche M9 de la puce DDR4 est connectée à la broche BG1 du côté SoC, c'est une puce DDP x16. Si la broche M9 est connectée à VSS, ce n'est pas une puce DDP x16.

<!-- Source EN PDF p.106, block 1225 -->

![Chiffre technique source — PDF 106](/docs/rockchip-ddr/assets/en-p106-figure1.webp)

<!-- Source EN PDF p.106, block 1226 -->

2\. Vérifiez le journal du chargeur du démarrage normal de la machine. Dans le journal d'informations sur la capacité DDR, si « Die BW=8 » s'affiche, cela confirme l'utilisation de la puce DDP x16.

<!-- Source EN PDF p.106, block 1227 -->

3\. Vérifiez la fiche de données de puce. Recherchez des indications explicites indiquant qu'il s'agit d'une puce DDP (Dual Die Package). Sinon, si la broche M9 est BG1, c'est une puce DDP x16; si c'est VSS, ce n'est pas le cas.

<!-- Source EN PDF p.106, block 1228 -->

#### 6.3.4 Impossible de trouver le fichier Test pour la machine {#634-cannot-find-the-testfile-for-the-machine}

<!-- Source EN PDF p.106, block 1229 -->

Vérifiez les mises à jour.

<!-- Source EN PDF p.106, block 1230 -->

Si une plate-forme plus récente ne dispose pas encore de TestFile correspondant, veuillez attendre la mise à jour de l'outil.

<!-- Source EN PDF p.106, block 1231 -->

Pour les plates-formes qui ont publié des TestFiles, les informations communes sur la capacité DDR ont généralement des TestFiles correspondants. Il existe de nombreux fichiers de test, veuillez donc revérifier. Si les informations sur la capacité DDR sont spéciales et que le TestFile correspondant est introuvable, veuillez le demander sur Redmine.

<!-- Source EN PDF p.106, block 1232 -->

#### 6.3.5 Raisons de l'interruption des tests {#635-reasons-for-test-interruption}

<!-- Source EN PDF p.106, block 1233 -->

1\. Pas "Run en tant qu'administrateur" sur Windows 7

<!-- Source EN PDF p.106, block 1234 -->

2\. Sélection incorrecte de TestFile (p. ex., inadéquation de la plate-forme, inadéquation de type DDR, inadéquation des informations de capacité DDR)

<!-- Source EN PDF p.107, block 1235 -->

3\. La machine n'a pas réintégré l'état d'essai et a été testée à plusieurs reprises

<!-- Source EN PDF p.107, block 1236 -->

4\. Le TestFile n'a pas été signé pour les machines à démarrage sécurisé

<!-- Source EN PDF p.107, block 1237 -->

5\. Outil et TestFile non mis à jour

<!-- Source EN PDF p.107, block 1238 -->

6\. Problème d'alimentation de la machine (par exemple, alimentation insuffisante en USB)

<!-- Source EN PDF p.107, block 1239 -->

7\. Problème de connexion USB, essayez de remplacer le câble ou d'utiliser un ordinateur différent pour tester

<!-- Source EN PDF p.107, block 1240 -->

8\. Si la machine est en mode Chargeur, essayez le mode Maskrom pour tester

<!-- Source EN PDF p.107, block 1241 -->

#### 6.3.6 Correspondance entre les messages d'erreur et les lignes de signaux matériels réelles {#636-correspondence-between-error-messages-and-actual-hardware-signal-lines}

<!-- Source EN PDF p.107, block 1242 -->

Le bus CA ne peut pas être échangé et la correspondance est généralement sans ambiguïté.

<!-- Source EN PDF p.107, block 1243 -->

S'il y a des erreurs dans le DQ dans les messages d'erreur, elles correspondent aux noms de broches du côté SoC. Attention à la partie commune des noms de broches, et non à la partie correspondant au type DDR. Par exemple, la figure suivante est une partie du schéma RK3528 DDR4, la partie commune des noms de broches est surlignée dans la zone verte; si l'outil signale une erreur DQ1_B, cela signifie qu'il y a un problème avec la ligne de signal correspondant à la pin DDRPHY_B_DQ1 sur la ligne de signal SoC, qui est la ligne de signal DDR4_DQU0_B.

<!-- Source EN PDF p.108, block 1244 -->

![Chiffre technique source — PDF 108](/docs/rockchip-ddr/assets/en-p108-figure1.webp)

<!-- Source EN PDF p.108, block 1245 -->

#### 6.3.7 TÉLÉCOPIEUR D'ESSAI DDR_UserTool, mais les rayons X ne montrent aucun problème de soudure {#637-ddr_usertool-test-fail-but-x-ray-shows-no-soldering-issues}

<!-- Source EN PDF p.108, block 1246 -->

Les rayons X peuvent ne pas détecter tous les problèmes de soudure. Il est toujours recommandé d'essayer de ressouder les puces DDR et le SoC.

<!-- Source EN PDF p.109, block 1247 -->

#### 6.3.8 Re-soudé, mais toujours le test ÉCHEC {#638-re-soldered-but-still-test-fail}

<!-- Source EN PDF p.109, block 1248 -->

1\. Sélection incorrecte de TestFile, ou outil et TestFile non mis à jour

<!-- Source EN PDF p.109, block 1249 -->

2\. Les joints de soudure à froid possibles du côté DDR et du côté SoC, les deux côtés doivent être re-soldants

<!-- Source EN PDF p.109, block 1250 -->

3\. Questions liées au processus des BPC, comme les traces non conductrices

<!-- Source EN PDF p.109, block 1251 -->

4\. Autres questions non liées au renouvellement de la DDR (problèmes liés aux puces de DDR, problèmes de conception du matériel, problèmes d'alimentation, etc.)

<!-- Source EN PDF p.109, block 1252 -->

#### 6.3.9 ÉCHEC du test d'un grand nombre de machines {#639-large-number-of-machines-test-fail}

<!-- Source EN PDF p.109, block 1253 -->

1\. Sélection incorrecte de TestFile, ou outil et TestFile non mis à jour

<!-- Source EN PDF p.109, block 1254 -->

2\. Problèmes liés à l'usine de montage ou au procédé de PCB

<!-- Source EN PDF p.109, block 1255 -->

3\. Autres questions non liées au renouvellement de la DDR (problèmes liés aux puces de DDR, problèmes de conception du matériel, problèmes d'alimentation, etc.)

<!-- Source EN PDF p.109, block 1256 -->

#### 6.3.10 D'autres questions doivent être posées sur Redmine {#6310-further-questions-need-to-be-asked-on-redmine}

<!-- Source EN PDF p.109, block 1257 -->

Pour améliorer l'efficacité de la communication, en plus de décrire clairement le problème, veuillez fournir les informations suivantes :

<!-- Source EN PDF p.109, block 1258 -->

1\. DP et fiche technique

<!-- Source EN PDF p.109, block 1259 -->

2\. Nombre de puces de DDR montées sur la carte, de préférence avec un schéma

<!-- Source EN PDF p.109, block 1260 -->

3\. TestFile utilisé

<!-- Source EN PDF p.109, block 1261 -->

4\. Proportion de machines anormales

<!-- Source EN PDF p.109, block 1262 -->

5\. DDR_Test_Log.txt dans le répertoire d'outils, fichier de connexion correspondant dans ressource\Log et journal de port série pendant les essais (s'il y a des machines normales, veuillez également fournir ces journaux à partir de machines normales pour analyse)

<!-- Source EN PDF p.109, block 1263 -->

6\. Journal de port série pendant la mise en marche (s'il y a des machines normales, veuillez également fournir le journal de la mise en marche des machines normales pour l'analyse)

<!-- Source EN PDF p.110, block 1264 -->

## 7. Chapitre-7 Guide du développeur de puces de roche HAL DDR CCE {#7-chapter-7-rockchip-developer-guide-hal-ddr-ecc}

<!-- Source EN PDF p.110, block 1265 -->

### 7.1 Applicabilité {#71-applicability}

<!-- Source EN PDF p.110, block 1266 -->

Ce document s'applique uniquement aux systèmes avec HAL et ne s'applique pas aux systèmes Linux.

<!-- Source EN PDF p.110, block 1267 -->

### 7.2 Explication de la terminologie {#72-terminology-explanation}

<!-- Source EN PDF p.110, block 1268 -->

| Abréviation | Descriptif |
|---|---|
| ECC | Code de correction d'erreur |
| SECECC | Code de correction d'erreur unique à un seul bit |
| DED-ECC | Code de correction d'erreur de détection de double erreur |
| DDR | SDRAM à double débit de données |
| CE | Erreur corrigible |
| UE | Erreur non corrigible |
| cs | sélection de puce |
| Rangée | Fait référence à l'adresse de la ligne DDR |
| ID de puce | Fait référence à l'identifiant de la puce DDR, non activé actuellement, veuillez ne pas en tenir compte |
| Groupe bancaire | Se réfère à l'adresse du groupe bancaire DDR4, ignorer pour d'autres types de DDR |
| Banque | Fait référence à l'adresse de la banque DDR |
| Col. | Fait référence à l'adresse de la colonne DDR |
| Position des bits | Fait référence à la position du bit corrigée par CE |

<!-- Source EN PDF p.110, block 1269 -->

### 7.3 Introduction {#73-introduction}

<!-- Source EN PDF p.110, block 1270 -->

L'ECC est synonyme de code de correction d'erreur, tandis que DDR ECC est utilisé pour la détection et la correction d'erreurs de données DDR. Le RK3568 prend en charge SideBand ECC, qui ajoute un canal dédié DDR pour stocker les données ECC à côté du canal de données DDR. L'ECC a la capacité de corriger les erreurs 1-bit et de détecter les erreurs 2-bit, connu sous le nom SEC/DED ECC (Single Error Correction/Double Error Detection).

<!-- Source EN PDF p.111, block 1271 -->

### 7.4 Activer DDR ECC {#74-enable-ddr-ecc}

<!-- Source EN PDF p.111, block 1272 -->

1\. Activer ECC : Le DDR ECC est automatiquement activé lorsqu'une puce est attachée à DDR_ECC_DQ0-7.

<!-- Source EN PDF p.111, block 1273 -->

2\. Fonction de DDR_ECC_DQ0-7: ECC utilise des données DQ 32 bits + des données ECC 7 bits. DDR_ECC_DQ0-7 stocke les données ECC calculées à partir de DQ0-DQ31. Par conséquent, une puce supplémentaire est nécessaire pour stocker les données ECC.

<!-- Source EN PDF p.111, block 1274 -->

3\. Exigences pour la puce ECC supplémentaire: La puce ECC supplémentaire doit correspondre au type, à la ligne, à la colonne et à la banque des puces attachées à DQ0-31.

<!-- Source EN PDF p.111, block 1275 -->

4\. Types DDR pris en charge : tous les types DDR prennent en charge ECC.

<!-- Source EN PDF p.111, block 1276 -->

### 7.5 Obtention des informations DDR ECC dans HAL {#75-getting-ddr-ecc-information-in-hal}

<!-- Source EN PDF p.111, block 1277 -->

Le comportement spécifique de vérification et de correction des erreurs du DDR ECC est réalisé par la conception IP. Le logiciel peut obtenir des informations pertinentes.

<!-- Source EN PDF p.111, block 1278 -->

#### 7.5.1 Configuration {#751-configuration}

<!-- Source EN PDF p.111, block 1279 -->

Dans le fichier hal_conf.h du projet, activez le module DDR ECC. Par exemple, comme pour rk3568, ajoutez le code suivant dans project/rk3568/src/hal_conf.h .

<!-- Source EN PDF p.111, block 1280 -->

```text
#define HAL_DDR_ECC_MODULE_ENABLED
```

<!-- Source EN PDF p.111, block 1281 -->

#### 7.5.2 Code et API {#752-code-and-api}

<!-- Source EN PDF p.111, block 1282 -->

```text
lib/hal/src/hal_ddr_ecc.c
```

<!-- Source EN PDF p.111, block 1283 -->

```text
lib/hal/inc/hal_ddr_ecc.h
```

<!-- Source EN PDF p.111, block 1284 -->

```text
/* Initialize DDR ECC related information */
HAL_Status HAL_DDR_ECC_Init(struct DDR_ECC_CNT *p);
/*
 * Get cumulative statistical information of DDR ECC, including the number of single-bit
 * correctable errors and double-bit detectable but uncorrectable errors
 */
HAL_Status HAL_DDR_ECC_GetInfo(struct DDR_ECC_CNT *p);
```

<!-- Source EN PDF p.111, block 1285 -->

#### 7.5.3 Exemple d'utilisation {#753-example-usage}

<!-- Source EN PDF p.111, block 1286 -->

Les logiciels de couche supérieure peuvent obtenir des informations DDR ECC via deux méthodes : l'interrogation logicielle et les interruptions matérielles.

<!-- Source EN PDF p.111, block 1287 -->

Méthode d'interrogation logicielle

<!-- Source EN PDF p.112, block 1288 -->

Exemple :

<!-- Source EN PDF p.112, block 1289 -->

```text
struct DDR_ECC_CNT eccInfo;
void HAL_DDR_ECC_TEST_POLL(void)
{
    uint32_t cpuID;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) { /* Use a CPU, thread, or other method to
initialize and poll DDR ECC status */
        HAL_DDR_ECC_Init(&eccInfo);
        while (1) { /* After initializing DDR ECC information,
poll to get DDR ECC information */
            HAL_DDR_ECC_GetInfo(&eccInfo); /* Cumulative CE and UE counts are stored
in the eccInfo structure */
            HAL_DelayMs(50);/* Polling interval, or other APIs to let the CPU idle */
        }
    }
}
```

<!-- Source EN PDF p.112, block 1290 -->

Méthode d'interruption matérielle

<!-- Source EN PDF p.112, block 1291 -->

Exemple :

<!-- Source EN PDF p.112, block 1292 -->

```text
struct DDR_ECC_CNT eccInfo;
void HAL_DDR_ECC_IRQHandler(uint32_t irq)
{
    HAL_DDR_ECC_GetInfo(&eccInfo);
}
void HAL_DDR_ECC_TEST_INT(void)
{
    uint32_t cpuID;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) { /* Use a CPU, thread, or other method to initialize DDR ECC
related */
        HAL_DDR_ECC_Init(&eccInfo);
        HAL_GIC_SetHandler(DDR_ECC_CE_IRQn, HAL_DDR_ECC_IRQHandler); /* Attach CE
interrupt service routine */
        HAL_GIC_SetHandler(DDR_ECC_UE_IRQn, HAL_DDR_ECC_IRQHandler); /* Attach UE
interrupt service routine */
        HAL_GIC_Enable(DDR_ECC_CE_IRQn); /* Enable CE interrupt
service */
        HAL_GIC_Enable(DDR_ECC_UE_IRQn); /* Enable UE interrupt
service */
    }
}
```

<!-- Source EN PDF p.112, block 1293 -->

Si une erreur ECC est détectée, imprimez les informations ECC acquises.

<!-- Source EN PDF p.113, block 1294 -->

```text
# 2 CE (correctable errors) detected
[HAL WARNING] DDR ECC error: CE, 2 errors, the last is in DDR cs 0, Row 0xa0, ChipID
0x0, BankGroup 0x0, Bank 0x5, Col 0x318, Bit position 0x10000000
# 1 UE (uncorrectable error) detected
[HAL ERROR] DDR ECC error: UE, 1 errors, the last is in DDR cs 0, Row 0xa0, ChipID
0x0, bankGroup 0x0, Bank 0x5, Col 0x354
```

<!-- Source EN PDF p.113, block 1295 -->

### 7.6 Poison des données DDR ECC {#76-ddr-ecc-data-poison}

<!-- Source EN PDF p.113, block 1296 -->

Il existe une méthode pour vérifier la fonctionnalité du DDR ECC. Une fois l’empoisonnement des données DDR ECC activé, l’écriture et la lecture à une adresse physique spécifique déclencheront le DDR ECC CE/UE.

<!-- Source EN PDF p.113, block 1297 -->

#### 7.6.1 Code et API {#761-code-and-api}

<!-- Source EN PDF p.113, block 1298 -->

```text
lib/hal/src/hal_ddr_ecc.c
```

<!-- Source EN PDF p.113, block 1299 -->

```text
lib/hal/inc/hal_ddr_ecc.h
```

<!-- Source EN PDF p.113, block 1300 -->

```text
/* Enable DDR ECC error injection */
HAL_Status HAL_DDR_ECC_PoisonEnable(struct DDR_ECC_CNT *p);
/* Disable DDR ECC error injection */
HAL_Status HAL_DDR_ECC_PoisonDisable(struct DDR_ECC_CNT *p);
```

<!-- Source EN PDF p.113, block 1301 -->

Par défaut, le poison de données de DDR ECC est une erreur décelable et correcte (CE). Pour le changer en

<!-- Source EN PDF p.113, block 1302 -->

erreurs à double bit détectables mais non corrigibles (UE), modifier comme suit :

<!-- Source EN PDF p.113, block 1303 -->

```text
static HAL_Status DDR_ECC_SMCPoison(uint32_t eccPoisonEn,
                                    struct DDR_ECC_CNT *priv)
{
    ...
    pShareMemCfg->eccPoisonMode = DDR_ECC_UE_DATA_POISON;
    ...
}
```

<!-- Source EN PDF p.113, block 1304 -->

#### 7.6.2 Exemple d'utilisation {#762-example-usage}

<!-- Source EN PDF p.113, block 1305 -->

```text
struct DDR_ECC_CNT eccInfo;
void DDR_ECC_PoisonTriger(struct DDR_ECC_CNT *priv)
{
    uint32_t volatile *p = NULL;
    printf("DDR_ECC debug: eccPoisonAddr = 0x%llx\n", priv->eccPoisonAddr);
    if (priv->eccPoisonAddr) {
        p = (uint32_t volatile *)priv->eccPoisonAddr;
        *p = 0x5aa5f00f; /* Write to the DDR ECC data poison physical address */
        HAL_DCACHE_CleanInvalidate(); /* If the address attribute is cacheable, flush Dcache
to ensure the write is successful */
        printf("DDR_ECC debug: %p = 0x%x, reread = 0x%x\n", p, *p, *p);
    }
}
void DDR_ECC_GetInfo(void)
{
    HAL_DDR_ECC_GetInfo(&eccInfo);
}
void HAL_DDR_ECC_TEST_POLL(void)
{
    uint32_t cpuID;
    uint32_t i = 10;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) {
        HAL_DDR_ECC_Init(&eccInfo);
        HAL_DDR_ECC_PoisonEnable(&eccInfo);/* Enable DDR ECC data poison, the physical
address for data poison will be saved in eccInfo.eccPoisonAddr */
        while (i) {
            DDR_ECC_GetInfo();
            HAL_DelayMs(50);
            i--;
            if (i == 5) {
                DDR_ECC_PoisonTriger(&eccInfo); /* Trigger DDR ECC error */
            }
        }
        HAL_DDR_ECC_PoisonDisable(&eccInfo);
    }
}
```

<!-- Source EN PDF p.114, block 1307 -->

### 7.7 Remarques {#77-notes}

<!-- Source EN PDF p.114, block 1308 -->

1\. Le DDR ECC utilisera l'espace DDR [0x100000, 0x1F0000]. Si cet espace n'est pas mappé dans MMU, un mappage doit être ajouté.

<!-- Source EN PDF p.114, block 1309 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
@@ -41,6 +41,8 @@ void MMU_CreateTranslationTable(void)
     // Define dram address space
    ...
+ MMU_TTSection(MMUTable, 0x100000, 0x100000 >> 20, Sect_Normal);
    ...
```

<!-- Source EN PDF p.114, block 1310 -->

2\. L'espace d'adressage physique pour le poison des données peut ne pas être mappé dans HAL, un mappage doit être ajouté. Par exemple, si l'adresse est 0x13576c20, ajoutez la modification suivante.

<!-- Source EN PDF p.115, block 1311 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
@@ -41,6 +41,8 @@ void MMU_CreateTranslationTable(void)
     // Define dram address space
    ...
+ MMU_TTSection(MMUTable, 0x13500000, 0x100000 >> 20, Sect_Normal);
    ...
```

<!-- Source EN PDF p.115, block 1312 -->

3\. Le DED ECC déclenchera une exception d’abandon des données du processeur. HAL ne le gère pas par défaut, donc si vous souhaitez imprimer l'erreur DDR ECC UE, ajoutez la modification suivante.

<!-- Source EN PDF p.115, block 1313 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/GCC/startup_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/GCC/startup_rk3568.c
@@ -237,6 +237,7 @@ void Reset_Handler(void)
  *----------------------------------------------------------------------------*/
 void Default_Handler(void)
 {
+ DDR_ECC_GetInfo();
     while(1);
 }
```

{% endraw %}
