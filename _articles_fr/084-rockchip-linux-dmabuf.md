---
title: 'Rockchip Linux DMA-BUF: Débogueurs de mémoire, IOVA et utilisation maximale'
description: Full RK3588 Linux 5.10 DMA-BUF debug macros, procfs et la mémoire de lecture vidéo source et des exemples de pic.
translation_key: 084-rockchip-linux-dmabuf
slug: 084-rockchip-linux-dmabuf
lang: fr
date: '2026-10-20'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- DMA-BUF
keywords: ArmSoM Rockchip Linux Linux linux dmabuf
excerpt: Full RK3588 Linux 5.10 DMA-BUF debug macros, procfs et la mémoire de lecture vidéo source et des exemples de pic.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux DMA-BUF: Débogueurs de mémoire, IOVA et utilisation maximale

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

Référence de la plateforme pour l'adaptation de ArmSoM, traduit de chinois V1.0.0. Portée de la source: RK3588, Linux 5.10. Aucun PDF en anglais n'a été fourni; l'anglais, le russe et l'allemand traduisent pleinement la source chinoise. L'allemand réutilise les URLs d'image de l'article anglais. Aucune combinaison de ArmSoM, SDK/BSP ou pilote spécifique n'a été confirmée ou testée matériellement. Vérifiez la configuration actuelle de SoC, la mise en page de la mémoire de carte, SDK/BSP, la configuration du noyau et l'implémentation du pilote. Code, adresses, journaux et mesures sont des exemples de sources, et non des résultats d'essais ArmSoM.

[Notes de rédaction](/docs/rockchip-linux-dmabuf/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

Cette source décrit le débogage DMA-BUF pour les fuites de mémoire, les erreurs de flux de données et les défaillances de la cartographie de mémoire. La source n'a pas de chiffres techniques; aucune n'est inventée.

| SoC source | Amande source |
| --- | --- |
| RK3588 | Linux 5.10 |

<!-- Source CN PDF p.4, unit 0 -->

## 1. Présentation {#1-introduction}

<!-- Source CN PDF p.4, unit 1 -->

DMABUF est une structure tampon pour le partage de mémoire entre les appareils multimédias. Les appareils peuvent partager la mémoire entre les processus à travers un descripteur de fichier DMABUF, en utilisant la copie zéro pour améliorer les performances et l'accès asynchrone pour réduire le couplage entre les modules.

<!-- Source CN PDF p.4, unit 2 -->

## 2. Changements Linux pour le débogage DMABUF {#2-linux-changes-for-dmabuf-debugging}

<!-- Source CN PDF p.4, unit 3 -->

### 2.1 DMABUF_DEBUG {#21-dmabuf_debug}

<!-- Source CN PDF p.4, unit 4 -->

La source BSP prend en charge le débogage DMABUF depuis Linux-5.10. Activez-le dans `arch/arm64/configs/rockchip_defconfig` :

<!-- Source CN PDF p.4, unit 5 -->

```text
CONFIG_DMABUF_DEBUG=y
```

<!-- Source CN PDF p.4, unit 6 -->

Avec cette macro activée, chaque DMABUF reçoit un nom par défaut formé à partir de pid+taskname, limité à 16 caractères. Exemple :

<!-- Source CN PDF p.4, unit 7 -->

```text
416-allocator@4.
```

<!-- Source CN PDF p.4, unit 8 -->

### 2.2 DMABUF_PROCFS {#22-dmabuf_procfs}

<!-- Source CN PDF p.4, unit 9 -->

La source BSP prend en charge les procfs DMABUF de Linux-5.10. Activez-le dans `arch/arm64/configs/rockchip_defconfig` :

<!-- Source CN PDF p.4, unit 10 -->

```text
CONFIG_RK_DMABUF_PROCFS=y
```

<!-- Source CN PDF p.4, unit 11 -->

Cela crée un nœud enfant `rk_dmabuf` sous `/proc/`, avec les nœuds de débogue suivants. Les commentaires ci-dessous sont conservés de la source chinoise:

<!-- Source CN PDF p.4, unit 12 -->

```text
dev # 显示所有DMABUF已经attach的device
sgt # 显示所有DMABUF的ScatterListTable，显示其IOVA
size # 显示所有DMABUF的total size
peak # 显示所有DMABUF的total size的峰值
```

Significations de nœuds : dev lists jointed devices; sgt montre ScatterListTable et IOVA; la taille indique la taille totale; le pic indique son maximum.

<!-- Source CN PDF p.4, unit 13 -->

### 2.3 DMABUF_DEBUG_ADVANCED {#23-dmabuf_debug_advanced}

<!-- Source CN PDF p.4, unit 14 -->

Cette sous-position DMABUF permet d'obtenir les adresses physiques de la mémoire DMABUF. Activez-le dans `arch/arm64/configs/rockchip_defconfig` :

<!-- Source CN PDF p.4, unit 15 -->

```text
CONFIG_DMABUF_DEBUG_ADVANCED=y
```

<!-- Source CN PDF p.5, unit 16 -->

Avec cette macro activée, tous les DMABUF sont attachés/mapés à travers un faux périphérique pour obtenir leur sgt. Cela aide `/proc/rk_dmabuf_sgt` à afficher tous les DMABUF IOVAs. Le chemin est conservé littéralement à partir de la source; vérifier contre le BSP en cours d'exécution.

<!-- Source CN PDF p.5, unit 17 -->

## 3. Questions et réponses {#3-questions-and-answers}

<!-- Source CN PDF p.5, unit 18 -->

### 3.1 Lecture vidéo RK3588 : fuite de mémoire DMABUF ? {#31-rk3588-video-playback-dmabuf-memory-leak}

<!-- Source CN PDF p.5, unit 19 -->

Activer les macros de débogage et inspecter la mémoire en entrant dans l'écran principal :

<!-- Source CN PDF p.5, unit 20 -->

```text
console:/ # cat /proc/rk_dmabuf/size
Total: 65552 KiB
```

<!-- Source CN PDF p.5, unit 21 -->

Lire une vidéo, sortir de la lecture, effacer l'historique de lecture et revenir à l'écran principal:

<!-- Source CN PDF p.5, unit 22 -->

```text
console:/ # cat /proc/rk_dmabuf/size
Total: 83948 KiB
```

<!-- Source CN PDF p.5, unit 23 -->

### 3.2 Mémoire de pic DMABUF lors de la lecture vidéo RK3588? {#32-peak-dmabuf-memory-during-rk3588-video-playback}

<!-- Source CN PDF p.5, unit 24 -->

Utilisez le noeud de débogage mpp pour inspecter la mémoire totale DMABUF utilisée pour la lecture vidéo :

<!-- Source CN PDF p.5, unit 25 -->

```text
console:/ # cat /proc/mpp_service/sessions-summary
fdc38100.rkvdec-core Total: 699760 KiB
```

<!-- Source CN PDF p.5, unit 26 -->

Utilisez le noeud DMABUF de débug pour inspecter la mémoire de pointe :

<!-- Source CN PDF p.5, unit 27 -->

```text
console:/ # cat /proc/rk_dmabuf/peak
Peak: 1544 MiB
```

<!-- Source CN PDF p.5, unit 28 -->

Réinitialisez le pic à zéro et observez à nouveau :

<!-- Source CN PDF p.5, unit 29 -->

```text
console:/ # echo 0 > /proc/rk_dmabuf/peak
```

{% endraw %}
