---
title: 'RK2118 NPU Quickstart, partie 3: firmware RT-Thread et DSP'
description: 'RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP · RKNN2 V2.5.0'
excerpt: 'RK2118 NPU Quickstart, partie 3: firmware RT-Thread et DSP'
translation_key: rknn-v250-rk2118-firmware
slug: rknn-v250-rk2118-firmware
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- Boîte à outils2
- Filetage RT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plate-forme pour RK_EVB1_RK2118G_V20 (RK2118) et son RT-Thread SDK correspondant. Aucune carte ArmSoM correspondante n'a été confirmée; ne transférez pas ces instructions directement à une autre SoC. Aucun noyau BSP ou Linux validé n'est spécifié et aucun test matériel ArmSoM n'a été effectué.

Source : local chinois et anglais RKNN2 RK2118 QuickStart V2.5.0; les numéros de section originaux sont conservés. Le chinois suit sa source; l'anglais, le russe et l'allemand suivent la source anglaise. Les noms de fichiers, URLs, commentaires et commandes en format PDF sont rejoins. La section 5.3 indique le point 3.1 pour le téléchargement du fil de travail, mais les étapes de téléchargement sont au 3.3.1. La commande Docker monte /rt-thread, tandis que la commande suivante utilise le chemin relatif rt-thread/...; vérifiez le répertoire de travail du conteneur. Cette divergence n'a pas été réécrite silencieusement. Les journaux d'échantillons, 45ms et les sorties de référence appartiennent à la source, et non aux tests ArmSoM. Les commandes d'installation non-découpées/dernières ne garantissent pas V2.5.0; vérifiez le SDK réel.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**RK2118 série de démarrage rapide · 3/5**

[RK2118 NPU quickstart, partie 1: matériel, connexions et console série](/fr/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU quickstart, partie 2: environnement hôte et installation Toolkit2](/fr/articles/rknn-v250-rk2118-host-environment/)

**RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP**

[RK2118 NPU quickstart, partie 4: conversion du modèle, entrées USB et résultats d'inférence](/fr/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU quickstart, partie 5: Docker, FAQ et références](/fr/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

### 3.3 Préparer le SDK RK2118 {#33-prepare-rk2118-sdk}

L'exemple de NPU est inclus dans le SDK RK2118, donc vous devez d'abord préparer le code source SDK RK2118.

#### 3.3.1 Téléchargement du répertoire {#331-repository-download}

- Télécharger l'outil repo. Si repo est déjà installé, veuillez sauter cette étape.

```text
git clone ssh://git@www.rockchip.com.cn/repo/rk/tools/repo -b stable
export PATH=/path/to/repo:$PATH
```

- Téléchargement du dépôt

```text
mkdir rt-thread
cd rt-thread
repo init --repo-url ssh://git@www.rockchip.com.cn/repo/rk/tools/repo -u ssh://git@www.rockchip.com.cn/rtos/rt-thread/rk/platform/release/manifests -b master -m rk2118.xml
.repo/repo/repo sync
```

Remarque : Ce projet nécessite l'autorisation d'accéder, veuillez communiquer avec Rockchip pour présenter une demande.

#### 3.3.2 Préparation de l ' environnement de compilation {#332-compilation-environment-preparation}

Veuillez consulter le répertoire Rockchip_Developer_Guide_RK2118_CN.pdf dans le répertoire rt-thread/Rockchips-docs/manuels/rk2118 pour construire l'environnement de développement.

#### 3.3.3 Compilation du firmware RK2118 {#333-rk2118-firmware-compilation}

##### 3.3.3.1 Activer le support RKNPU {#3331-enable-rknpu-support}

Reportez-vous au chapitre 4, « Compilation de micrologiciels CPU », de Rockchip_Developer_Guide_RK2118_CN.pdf pour compiler le micrologiciel et activer le support RKNPU. Retournez au répertoire principal du projet rt-thread et exécutez la commande suivante :

```text
cd bsp/rockchip/rk2118
cp board/evb1_v20/defconfig_npu_demo .config
scons --menuconfig
```

Veuillez vous assurer que les options suivantes sont activées :

```text
RT-Thread Components --->
  [*] DFS: device virtual file system --->
       [*] Using posix-like functions, open/read/write/close
       [*] Using working directory
       (4) The maximal number of mounted file system
       (4) The maximal number of file system type
       (16) The maximal number of opened files
       [*] Using mount table for file system
       [*] Enable elm-chan fatfs
RT-Thread board config --->
  [*] using DRAM, only available for RK2118B or RK2118G
  [*] Enable hifi4 driver
  HIFI4 Project --->
    [*] HIFI4 Projects
    (X) npu Demo
  rknn dsp communication config --->
    [*] Enable rknn dsp demo communication for rk2118
RT-Thread rockchip RK2118 drivers --->
  Enable RKNPU Driver --->
    [*] Enable RKNPU Driver
    (X) RKNPU Driver in DSP
```

Remarques :

- board/evb1_v20/defconfig_npu_demo inclut déjà toutes les options énumérées ci-dessus, de sorte que la configuration manuelle est généralement inutile. scons --menuconfig ne devrait être utilisé que pour une inspection ou une expérimentation temporaire.

- Pour l'emplacement du pilote NPU, sélectionnez "RKNPU Driver in DSP" ( RT_USING_RKNPU_DSP_DRIVER). Dans ce SDK, la démo NPU exécute le firmware RKNN sur HIFI4 DSP0 (composants/hifi4/samples/rk2118/npu_demo), tandis que CPU0 communique avec le DSP par rknn_demo_server . Le chemin direct "RKNPU Driver in RTT" du CPU n'est pas compatible avec cette démo.

- Après la sélection de "npu Demo", les composants de communication DSP RKNN sont automatiquement sélectionnés, et le fichier de mise en page de mémoire DSP components/hifi4/samples/rk2118/npu_demo/mem_layout.h est automatiquement corrigé. Aucune configuration manuelle n'est requise.

- Chaque fois que build.sh est exécuté, .config est écrasé avec le defconfig correspondant. Pour les modifications de configuration persistantes, modifier directement le tableau/evb1_v20/defconfig_npu_demo.

- La commande de construction et d'emballage du firmware pour cette carte est : ./build.sh board/evb1_v20/package-file npu_demo

Cela génère Image/update.img , qui comprend les partitions dsp0 , dsp1 , et dsp2 pour npu_demo .

##### 3.3.3.2 Compiler le firmware et le paquet {#3332-compile-firmware-and-package}

```text
cd bsp/rockchip/rk2118
./build.sh board/evb1_v20/package-file npu_demo
```

Cette commande effectue les étapes de construction et d'emballage en une seule opération :

1. Supprimez .config avec la carte/evb1_v20/defconfig_npu_demo , puis construisez le firmware CPU0/CPU1.

2. Invoquer mkimage.sh vers le paquet dsp0.bin , dsp1.bin , et dsp2.bin à partir de composants/hifi4/rtt/dsp_fw/npu_demo/ dans l'image comme partitions de firmware DSP ( Type=0x400 ).

3. Générer l'image finale à Image/update.img .

Remarques :

- Si seul le code côté CPU est modifié, vous pouvez exécuter scons -j32 pour reconstruire le firmware, puis exécuter ./mkimage.sh board/evb1_v20/package-file npu_demo pour emballer l'image.

- Si le projet DSP est modifié (par exemple, composants/hifi4/samples/rk2118/npu_demo/npu_demo_dsp0), vous devez d'abord reconstruire le projet Xtensa pour régénérer dsp0.bin sous rtt/dsp_fw/npu_demo/ , puis exécuter la commande packaging. Sinon, l'image contiendra toujours l'ancien firmware DSP.

- Le chemin de partition du firmware DSP est automatiquement mis à jour par le deuxième argument vers mkimage.sh ( npu_demo ). Ne modifiez pas manuellement le fichier de paquets.

##### 3.3.3.3 Logiciels de programmation {#3333-flashing-firmware}

Reportez-vous à la section 4.1.3.4, « Brûlage de logiciels », de Rockchip_Developer_Guide_RK2118_CN.pdf pour activer le firmware sur le tableau de développement. Vous pouvez également utiliser l'outil de mise à jour inclus avec le SDK pour flasher update.img :

```text
upgrade_tool uf Image/update.img
```

{% endraw %}
