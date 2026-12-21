---
title: 'Rockchip Dr.G: diagnostic d''affichage, fréquences et tests RGA/GPU/VOP'
description: 'Rockchip Dr.G: diagnostic d''affichage, fréquences et tests RGA/GPU/VOP'
excerpt: 'Rockchip Dr.G: diagnostic d''affichage, fréquences et tests RGA/GPU/VOP'
translation_key: 267-rockchip-dr-g
slug: 267-rockchip-dr-g
lang: fr
date: '2026-10-30'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Ce guide suit la source bilingue du Dr G V1.5 pour les plateformes Rockchip Android 7.1/8.1/9.0 avec noyau 4.4. Les cartes ArmSoM et les nouveaux BSP n'ont pas été testés : vérifier les bibliothèques SoC, noyau, 32 bits, outils et pilotes. Tous les résultats capturés sont des exemples de fabricant, et non des mesures ArmSoM. Le PDF bilingue partage un ensemble d'images terminales, conservées dans les quatre langues; aucun ensemble d'anglais distinct n'a été fourni. Les conflits entre les commandes et les descriptions sont identifiés là où ils se produisent plutôt que corrigés silencieusement. Voir [Document ArmSoM](https://docs.armsom.org/).

## 1 Principales fonctions {#1-main-functions}

Le Dr G combine des scripts et des applications de déboguage d'écran de routine en un outil de diagnostic automatique : collecte d'informations/log, requêtes/réglages de fréquence, requêtes/réglages prioritaires pour bus, tests automatiques RGA/GPU/VOP et analyse automatique du journal. Les lecteurs peuvent enquêter eux-mêmes sur certains problèmes. Collecter des journaux et l'état du système réduit les échanges préliminaires et la synchronisation des codes entre les clients et les développeurs.

## 2 Dépendances de la plate-forme {#2-platform-dependencies}

### 2.1 Plates-formes prises en charge {#21-supported-platforms}

La source cible le noyau 4.4. Les plateformes listées et les versions Android suivent; la commande d'aide est:

| SoC | Android |
|---|---|
| RK3368 | 7.1, 8.1, 9.0 |
| RK3288 | 7.1, 8.1, 9.0 |
| RK3399 | 7.1, 8.1, 9.0 |
| RK3328 | 8.1, 9.0 |
| RK3126C | 8.1, 9.0 |
| RK3326 | 8.1, 9.0 |

```sh
dr-g -h
```

![Commande d'aide (PDF 6)](/docs/rockchip-dr-g/images/bilingual-p006-1.webp)

Commande d'aide (PDF 6)

### 2.2 Dépendances Android {#22-android-dependencies}

Pour la compatibilité entre les plateformes, Dr.G est un binaire 32 bits, recommandé sous `/system/bin`. Si une bibliothèque est manquante, comme `librga.so not found`, copiez le `.so` correspondant de `/vendor/lib/` à `/system/lib/`; le script push de source , effectue automatiquement cela.

![Erreur de dépendance librga (PDF 6)](/docs/rockchip-dr-g/images/bilingual-p006-2.webp)

Erreur de dépendance librga (PDF 6)

### 2.3 Archives exécutables {#23-executable-archives}

| Archive | Android |
|---|---|
| `dr-g-release_for_Android_7.1_v1.5.tar.gz` | 7.1 |
| `dr-g-release_for_Android_8.1_v1.5.tar.gz` | 8.1 |
| `dr-g-release_for_Android_9.0_v1.5.tar.gz` | 9.0 |

Extraire l'archive correspondante, assurer la connectivité ADB et travailler `adb root`, `adb remount` et `adb shell`, puis exécuter `only_push_dr-g.bat` pour installer sur le tableau cible et y diagnostiquer.

![Script d'installation (PDF 7)](/assets/localized/figures/en/f9759d69d8ccfcf9caf2.webp)

Script d'installation (PDF 7)

## 3 Utilisation {#3-usage}

### 3.1 Information du système et saisie des journaux {#31-system-information-and-log-capture}

#### 3.1.1 Commande {#311-command}

```sh
dr-g -dump-info
```

Collecte `manifest.xml`, `commit_id.xml`, `build.prop`, `anr_trace`, `logcat`, `dmesg`, priorités d'entrées-sorties, fréquences/tensions de courant CPU/GPU/DDR et fréquences maximales, `vop_clk_summary`, état de clôture de courant, `dumpsys SurfaceFlinger`, et processus de courant à partir de `ps`. Produits `/data/dr-g-file/dumpInfo.tar`.

![Exemple d'information du système (PDF 8)](/docs/rockchip-dr-g/images/bilingual-p008-1.webp)

Exemple d'information du système (PDF 8)

#### 3.1.2 Scénarios {#312-scripts}

Double-cliquez sur `push_and_pull_dr-g.bat` pour collecter des informations et enregistrer `dumpInfo.tar` dans un répertoire nommé time sous le chemin courant. Utilisez `only_push_dr-g.bat` uniquement pour installer l'outil pour d'autres fonctions, ou `only_pull_dr-g.bat` seulement pour récupérer l'archive.

![Capture en une seule étape (PDF 9)](/assets/localized/figures/en/478c44fe50a929e49a95.webp)

Capture en une seule étape (PDF 9)

### 3.2 Demandes et paramètres de fréquence {#32-frequency-queries-and-settings}

#### 3.2.1 Mode d ' efficacité maximal {#321-maximum-performance-mode}

```sh
dr-g -sys-set perf
```

Définit les CPU, GPU et DDR à leurs fréquences les plus élevées et désactive le contrôle thermique, en imprimant les nouvelles fréquences pour le débogage de performance d'application. La source désactive explicitement le contrôle thermique; contrôle du refroidissement dans un environnement de débogage contrôlé.

![Fréquences maximales (PDF 9)](/docs/rockchip-dr-g/images/bilingual-p009-2.webp)

Fréquences maximales (PDF 9)

#### 3.2.2 Fréquences actuelles {#322-current-frequencies}

```sh
dr-g -sys-set info
```

Imprime les fréquences CPU/GPU/DDR actuelles et l'état de commande thermique pour le débogage d'application.

![Demande de fréquence (PDF 10)](/docs/rockchip-dr-g/images/bilingual-p010-1.webp)

Demande de fréquence (PDF 10)

#### 3.2.3 Définir les niveaux GPU {#323-set-gpu-levels}

```sh
dr-g -sys-set gpu low
dr-g -sys-set gpu mid
dr-g -sys-set gpu high
```

Pour le diagnostic de goulot d'étranglement GPU, ces commandes fixent CPU et DDR à la fréquence maximale et sélectionnent l'entrée GPU basse, moyenne ou élevée dans la table de fréquences pour comparer le comportement de l'application.

![Faible du GPU (PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-1.webp)

Faible du GPU (PDF 11)

![GPU milieu (PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-2.webp)

GPU milieu (PDF 11)

![GPU haut (PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-3.webp)

GPU haut (PDF 11)

#### 3.2.4 Définir les niveaux de processeur {#324-set-cpu-levels}

```sh
dr-g -sys-set cpu low
dr-g -sys-set cpu mid
dr-g -sys-set cpu high
```

Pour le diagnostic du goulot d'étranglement du processeur, ces commandes fixent le GPU et le DDR à une fréquence maximale et sélectionnent l'entrée CPU basse, moyenne ou élevée dans la table de fréquences pour comparer le comportement de l'application.

![Faible du processeur (PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-1.webp)

Faible du processeur (PDF 12)

![CPU milieu (PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-2.webp)

CPU milieu (PDF 12)

![CPU élevé (PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-3.webp)

CPU élevé (PDF 12)

#### 3.2.5 Définir les niveaux de DDR {#325-set-ddr-levels}

```sh
dr-g -sys-set ddr low
dr-g -sys-set ddr mid
dr-g -sys-set ddr high
```

Pour le diagnostic de goulot d'étranglement DDR, ces commandes fixent CPU et GPU à la fréquence maximale et sélectionnent l'entrée basse, moyenne ou haute DDR dans la table de fréquences pour comparer le comportement de l'application.

![Faible taux de DDR (PDF 13)](/docs/rockchip-dr-g/images/bilingual-p013-1.webp)

Faible taux de DDR (PDF 13)

![DDR milieu (PDF 13)](/docs/rockchip-dr-g/images/bilingual-p013-2.webp)

DDR milieu (PDF 13)

![Haut niveau de DDR (PDF 14)](/docs/rockchip-dr-g/images/bilingual-p014-1.webp)

Haut niveau de DDR (PDF 14)

#### 3.2.6 Rétablir l'échelle de fréquence {#326-restore-frequency-scaling}

```sh
dr-g -sys-set reset
```

Restaurer l'échelle de fréquence du système pour le contrôle thermique CPU, DDR et GPU et ré-activé.

![Remettre à l'échelle (PDF 14)](/docs/rockchip-dr-g/images/bilingual-p014-2.webp)

Remettre à l'échelle (PDF 14)

### 3.3 Priorité pour les autobus {#33-bus-priority}

#### 3.3.1 Demande {#331-query}

```sh
dr-g -io-qos get
```

Affiche les priorités du bus et une table de noms numérotés pour les réglages suivants.

![Priorités des E/S (PDF 15)](/docs/rockchip-dr-g/images/bilingual-p015-1.webp)

Priorités des E/S (PDF 15)

#### 3.3.2 Ensemble {#332-set}

Sélectionnez l'élément correspondant de la table; `pri_num` est `0~3`. Estampes de succès `io_qos set SUCCESS !!!`.

```sh
dr-g -io-qos set
dr-g -io-qos set 4 1
dr-g -io-qos set 1 2
dr-g -io-qos set 0 1
```

Les premiers exemples définissent l'élément `[4]` à 1 et `[1]` à 2. La troisième commande `set 0 1` est en conflit avec les deux commentaires sources, selon lesquels l'élément `[0]` est réglé à 0. Les deux sont conservés; vérifier par rapport à l'aide de l'outil réel avant l'exécution.

![Définir la priorité des E/S (PDF 16)](/docs/rockchip-dr-g/images/bilingual-p016-1.webp)

Définir la priorité des E/S (PDF 16)

### 3.4 Essais automatiques RGA {#34-rga-automatic-tests}

#### 3.4.1 Renseignements {#341-information}

```sh
dr-g -rga info
```

Imprime la version RGA, les formats de matériel pris en charge, les facteurs de graduation et la résolution d'entrée/sortie maximale.

![Renseignements sur l'ARG (PDF 16)](/docs/rockchip-dr-g/images/bilingual-p016-2.webp)

Renseignements sur l'ARG (PDF 16)

#### 3.4.2 Auto-essai {#342-self-test}

```sh
dr-g -rga test
```

Tests de conversion, de mise à l'échelle, de rotation et de composition dans des formats supportés, comparant les CRCs résultats avec les CRCs enregistrés. La source traite les erreurs d'appariement comme une indication d'un problème RGA système.

![Autotest RGA (PDF 17)](/docs/rockchip-dr-g/images/bilingual-p017-1.webp)

Autotest RGA (PDF 17)

#### 3.4.3 Efficacité {#343-efficiency}

```sh
dr-g -rga perf
```

Utilise la fréquence de DDR et l'aclk RGA pour calculer les temps théoriques pour 720p, 1080p et 4k, puis compare les temps mesurés aux attentes.

![Efficacité de la RGA (PDF 17)](/docs/rockchip-dr-g/images/bilingual-p017-2.webp)

Efficacité de la RGA (PDF 17)

#### 3.4.4 Démo {#344-demo}

Paramètres sélectionnez les opérations RGA; les données source et destination sont dans le répertoire de données. La chaîne de paramètres après `-rga demo` doit être contiguë, sans espaces.

```sh
dr-g -rga demo
dr-g -rga demo sw1280sh720sf0dw1280dh720df0rt2sx0sy0dx0dy0
```

![Données de sources RGA (PDF 18)](/docs/rockchip-dr-g/images/bilingual-p018-1.webp)

Données de sources RGA (PDF 18)

![Données sur les destinations RGA (PDF 18)](/docs/rockchip-dr-g/images/bilingual-p018-2.webp)

Données sur les destinations RGA (PDF 18)

Les tables de paramètres (les valeurs d'orthographe source `alpah` et blit 105/405 sont conservées sans en déduire leur radix):

| Alpah | blanc | Formule |
|---|---|---|
| bd1 | 105 | `src + dst*(1-alpha)` |
| bd2 | 405 | `src*alpha + dst*(1-alpha)` |

| Paramètre | Rotation |
|---|---|
| rt1 | rotation 90 |
| (a) | rotation180 |
| ,a | rotation270 |
| ,a | mirrorH |
| rt5 | mirrorV |

| Paramètre | Formater |
|---|---|
| sf0 | RGBA8888 |
| sf1 | RGBX8888 |
| sf2 | BGRA8888 |
| Sf3 | RGB888 |
| Sf4 | RGB565 |
| sf5 | NV12 |
| Sf6 | NV21 |
| sf7 | YV12 |
| sf8 | YV21 |
| sf9 | NV16 |
| sf10 | NV61 |
| Sf11 | YV16 |
| Sf12 | YV61 |

L'exemple fait tourner `/data/in0w1280-h720-rgba8888.bin` de 180° en `/data/out0w1280-h720-rgba8888.bin`. Tirez les données brutes pour inspection avec un spectateur. La capture d'écran affiche le chemin `out0w1280-h720-rgba8888.bin` correspondant.

![Journal de sortie RGA (PDF 19)](/docs/rockchip-dr-g/images/bilingual-p019-1.webp)

Journal de sortie RGA (PDF 19)

![Résultat de la rotation RGA (PDF 20)](/assets/localized/figures/en/cbe433a663ba92881fd1.webp)

Résultat de la rotation RGA (PDF 20)

### 3.5 Essais automatiques GPU {#35-gpu-automatic-tests}

#### 3.5.1 Charge maximale {#351-maximum-load}

```sh
dr-g -gpu max-load
dr-g -gpu max-load 100
dr-g -gpu max-load-bg
```

Ajouter une durée en secondes : 100 marches pendant 100 secondes à environ 100 % de charge, pour des tests de vieillissement ou de charge système. `max-load-bg` fonctionne en arrière-plan sans changer l'image de premier plan; d'autres comportements correspondent à `max-load`. Certaines lignes sources ont divisé `max-load` en `max -load`; l'exemple continu sur la même page établit le paramètre joint.

![Charge maximale du GPU (PDF 20)](/docs/rockchip-dr-g/images/bilingual-p020-2.webp)

Charge maximale du GPU (PDF 20)

#### 3.5.2 Taux maximal d'encadrement {#352-maximum-frame-rate}

```sh
dr-g -gpu max-fps
```

Le shell imprime le taux maximum de trame de l'application GPU dans le système actuel. La source l'assimile à l'affichage de rafraîchissement et conseille de vérifier la configuration si elle diffère grandement de 60fps. C'est le contexte de test source, pas une exigence que chaque écran utilise 60Hz.

![Taux maximum de trame GPU (PDF 21)](/docs/rockchip-dr-g/images/bilingual-p021-1.webp)

Taux maximum de trame GPU (PDF 21)

#### 3.5.3 Performance {#353-performance}

```sh
dr-g -sys-set perf
dr-g -gpu perf
```

Avant de tester le CPU/DDR/GPU à la fréquence maximale. Les épreuves se sont écoulées et les temps de référence de la plate-forme; la source considère que le temps supérieur à 10 % à la référence est sous-utilisé.

![Performance du GPU (PDF 21)](/docs/rockchip-dr-g/images/bilingual-p021-2.webp)

Performance du GPU (PDF 21)

#### 3.5.4 Support de la version GLES {#354-gles-version-support}

```sh
dr-g -gpu gles11
```

![GLES 1.1 (PDF 22)](/docs/rockchip-dr-g/images/bilingual-p022-1.webp)

GLES 1.1 (PDF 22)

```sh
dr-g -gpu gles20
```

![GLES 2.0 (PDF 22)](/docs/rockchip-dr-g/images/bilingual-p022-2.webp)

GLES 2.0 (PDF 22)

```sh
dr-g -gpu gles30
```

![GLES 3.0 (PDF 22)](/docs/rockchip-dr-g/images/bilingual-p022-3.webp)

GLES 3.0 (PDF 22)

Après exécution, le shell imprime les informations EGL pour GLES 1.1, 2.0 et 3.0. Le paragraphe gles11 dit que -GLES1.0-0- est parvenu, en conflit avec le titre et la commande 1.1. Il s'agit d'un écart de source pour vérifier la production réelle.

#### 3.5.5 OpenCL {#355-opencl}

```sh
dr-g -cl
```

La source est composée de `dr-g –cl` avec un long tiret; la capture d'écran du terminal établit ASCII `-cl`. `OpenCL test OK !` indique que la plate-forme passe le test de support OpenCL source.

![Essai OpenCL (PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-1.webp)

Essai OpenCL (PDF 23)

#### 3.5.6 Vulkan {#356-vulkan}

```sh
dr-g -vk info
```

Imprime la version Vulkan, les extensions et fonctionnalités supportées.

![Information sur les Vulkans (PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-2.webp)

Information sur les Vulkans (PDF 23)

```sh
dr-g -vk test
```

Dessine un triangle simple. Un triangle visible plus `vulkan test ok` indique que l'environnement du pilote de Vulkan passe ce test.

![Résultats de l'essai Vulkan (PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-3.webp)

Résultats de l'essai Vulkan (PDF 23)

### 3.6 Essais automatiques VOP {#36-vop-automatic-tests}

#### 3.6.1 Charge maximale de DDR {#361-maximum-ddr-load}

```sh
dr-g -vop -c chip-type
```

Configure VOP et augmente la charge de DDR pour tester la sortie correcte de l'image dans des conditions de DDR prédéfinies. `chip-type`: `rk3399`, `rk3326`, `rk3368`, `rk3328`, `rk3288`, `rk3128`, `rk3188`. Cette liste de paramètres diffère de §2.1; elle n'établit pas de support de plateforme plus large.

![Charge maximale de VOP (PDF 24)](/docs/rockchip-dr-g/images/bilingual-p024-1.webp)

Charge maximale de VOP (PDF 24)

#### 3.6.2 Démo VOP {#362-vop-demo}

Paramètres configurez la sortie d'image pour un `win_id` choisi, aidant le débogage du panneau. Syntaxe et exemple:

```sh
dr-g -vop -w <win_id>@<crtc_id>:<src_left>,<src_top>,<src_w>,<src_h>:<dst_left>,<dst_top>,<dst_w>,<dst_h>[#zpos][@<format>]
dr-g -vop -w 0@0:0,0,1536,2048:0,0,1536,2048#1@AR24 -f 1536x2048@AR24
```

![Source de la VOP (PDF 25)](/docs/rockchip-dr-g/images/bilingual-p025-1.webp)

Source de la VOP (PDF 25)

![Destination VOP (PDF 25)](/docs/rockchip-dr-g/images/bilingual-p025-2.webp)

Destination VOP (PDF 25)

### 3.7 Détection automatique des journaux {#37-automatic-log-detection}

#### 3.7.1 Registres actuels {#371-current-logs}

```sh
dr-g -log-ans
```

Correspond aux règles d'erreur prédéfinies, ce qui permet de mettre en garde et de proposer des modifications sur une correspondance. La préparation des règles à l'avance permet à l'outil d'imprimer directement la ligne pertinente et réduit la recherche manuelle à travers des journaux complexes.

![Analyse des registres (PDF 26)](/docs/rockchip-dr-g/images/bilingual-p026-1.webp)

Analyse des registres (PDF 26)

#### 3.7.2 Règles XML {#372-xml-rules}

`log_id` est l'ID du journal des règles; `match_str` est la chaîne correspondante; `advice` est l'action suggérée.

![Règles XML originales (PDF 26)](/docs/rockchip-dr-g/images/bilingual-p026-2.webp)

Règles XML originales (PDF 26)

```sh
<collection instructions="This is the rule of log analysis">
<rule>
  <log_id>1</log_id>
  <match_str>Kernel module may not have been loaded</match_str>
  <advice>此报错是由于kernel以module的形式加载mali驱动，且加载失败了，/dev/mali0节点并未被生成。建议：检查/system/lib/module下是否有该模块的.ko文件。或采用build_in的方式编译该驱动。</advice>
</rule>
<rule>
  <log_id>2</log_id>
  <match_str>Runtime and build version of gralloc private structure does not match for handle</match_str>
  <advice>Gralloc版本与预期版本对不上。建议：请同步SDK对应匹配的Gralloc版本。</advice>
</rule>
<rule>
  <log_id>3</log_id>
  <match_str>Failed to set damage region on surface</match_str>
  <advice>此报错多发生在安卓8.1系统，是hwui框架代码，在abandon之后，无返回直接报fatal导致的。可以参考redmine:189373</advice>
</rule>
<rule>
  <log_id>4</log_id>
  <match_str>beginning of crash</match_str>
  <advice>发现有Android Crash信息，可以搜索关键字：beginning of crash定位，查看堆栈</advice>
</rule>
</collection>
```

La capture d'écran XML est transcrite en texte copiable, conservant les champs de conseils chinois originaux. Les règles conseillent : vérifier le module Mali ou le construire dans ; synchroniser SDK-matching Gralloc ; pour Android8.1 hwui fatal après abandon voir redmine:189373 ; rechercher le début de l'écrasement pour la pile.

{% endraw %}
