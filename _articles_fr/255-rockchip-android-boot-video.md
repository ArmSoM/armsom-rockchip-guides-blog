---
title: Rockchip Android vidéo de démarrage
description: Configurer les fichiers vidéo de démarrage d'Android Rockchip, durée de lecture, volume et délai de démarrage.
excerpt: Configurer les fichiers vidéo de démarrage d'Android Rockchip, durée de lecture, volume et délai de démarrage.
translation_key: 255-rockchip-android-boot-video
slug: 255-rockchip-android-boot-video
lang: fr
date: '2026-10-26'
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


Source:RK-SM-YF-505 V1.0.0, Chinois. Ce document Rockchip SDK fonctionnement, personnalisation et utilisation vidéo, pas les tests ArmSoM ou le support SDK plus récent. Aucune commande exécutée. Tous les chiffres sont des originaux de source chinoise; aucune source anglaise n'a été fournie.

## 1 Aperçu général {#1-overview}

Ce guide explique le principe d'exploitation, la personnalisation et l'utilisation de la vidéo de démarrage Android. Pour une configuration rapide, passez au chapitre 3.

## 2 Fonctionnement vidéo de démarrage {#2-boot-video-operation}

Pour une utilisation rapide voir §3. L'animation de démarrage native est étendue avec la lecture/le contrôle de bootvideo. Un autre changement important traite l'audio de démarrage-vidéo dans le service audio pour maintenir un volume stable. Le diagramme de flux original est divisé en deux objets d'image, montrés consécutivement ci-dessous.

![Flux vidéo de démarrage, partie supérieure](/docs/rockchip-android-boot-video/images/bootvideo-flow.webp)

Flux de vidéo de démarrage, partie supérieure - Figure source originale; page 6 (PDF).

![Flux vidéo de démarrage, continuité](/docs/rockchip-android-boot-video/images/audio-flow.webp)

Flux de vidéo,continuation - Figure source originale; page 6 (PDF).

## 3 Utilisation {#3-usage}

### 3.1 Activer et désactiver {#31-enable-and-disable}

La vidéo de démarrage RKSDK décrite intègre déjà la vidéo de démarrage. Ajouter la macro dans device/rockchip/common/BoardConfig.mk:true active,false désactive. Sélectionnez un réglage, pas les deux.

```make
BOOT_VIDEO_ENABLE ?= true
```

```make
BOOT_VIDEO_ENABLE ?= false
```

### 3.2 Emplacement du fichier vidéo {#32-video-file-location}

Placez bootanimation.ts préparé à l'appareil/puce/common/bootvideo/bootanimation.ts. Le code par défaut reconnaît ce nom de fichier; d'autres formats pris en charge peuvent être renommés bootanimation.ts sans conversion. Le renaming n'ajoute pas de support codec. Construisez-le dans le répertoire multimédia partition système ; la capture d'écran source affiche la sortie suivante.

### 3.3 Construction de la sortie {#33-build-output}

Une compilation réussie copie bootanimation.ts dans le répertoire multimédia de la partition système. La capture d'écran source affiche ce chemin de sortie RK3328 BOX :

```text
out/target/product/rk3328_box/system/media/bootanimation.ts
```

![Construire la sortie](/docs/rockchip-android-boot-video/images/installed-file.webp)

Construisez la sortie - Figure source originale; page 7 (CN) en format PDF.

### 3.4 Prescriptions relatives aux vidéos {#34-video-requirements}

En principe, toute vidéo normalement jouée dans l'application locale de Media Center box est appropriée. Boot démarre de nombreux services sous charge élevée, cependant, alors choisissez la capacité de puces correspondant au matériel et préférez les formats décodables matériel. Maximum recommandé:RK3328/RK3228H 1080p;RK322x/RK312x 720p.

### 3.5 Contrôle des biens {#35-property-controls}

| Propriété | Valeurs et comportement |
| --- | --- |
| persistent.sys.bootvideo.enable | true sur;faux off |
| persistent.sys.bootvideo.showtime | -2 par défaut:lisez la durée de la vidéo et lisez complètement. -1:pas de minuterie;arrêtez immédiatement à la demande finale du système. Entier positif:secondes, par exemple 20 joue20s et tient la dernière image si la vidéo finit plus tôt. Doit être &gt;0 dans ce mode; ci-dessus120 est plafonné à120s. |
| persistent.sys.bootvideo.vol | 1–100;maximum100 |
| persistent.sys.bootvideo.delaytime | Délai de lecture du débogueur ≥0 secondes;5 means5s |

## 4 Q&A {#4-qa}

La source dit qu'il faut ajouter - , aucune autre question et réponse n'est fournie.

{% endraw %}
