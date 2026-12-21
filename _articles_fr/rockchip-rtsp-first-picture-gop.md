---
title: Mesurer l’effet du GOP sur l’arrivée de la première image d’une caméra Rockchip
description: Une connexion réseau réussie, la réception de données compressées, le décodage de la première image et l'affichage de l'image sont quatre moments.
excerpt: Une connexion réseau réussie, la réception de données compressées, le décodage de la première image et l'affichage de l'image sont quatre moments. Si l'aperçu est accessible au milieu du flux vidéo, le décodeur devra peut-être attendre que l'image et les paramètres associés commencent le décodage de manière indépendante. Mesurez d'abord l'intervalle entre chaque étape, puis décidez d'ajuster l'encodeur ou le lecteur.
translation_key: rockchip-rtsp-first-picture-gop
slug: rockchip-rtsp-first-picture-gop
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Si l'aperçu est accessible au milieu du flux vidéo, le décodeur devra peut-être attendre que l'image et les paramètres associés commencent le décodage de manière indépendante. Mesurez d'abord l'intervalle entre chaque étape, puis décidez d'ajuster l'encodeur ou le lecteur.

## Concevoir une expérience d'accès intermédiaire

Conservez le débit de code et la fréquence d'images identiques à ceux du client, entrez de manière répétée le même flux de code à partir de moments différents et enregistrez la distribution temporelle depuis la réception du premier paquet jusqu'à l'affichage de la première image. Comparez les points d'accès aléatoires et les emplacements des jeux de paramètres dans le flux de code. Si la durée de démarrage change périodiquement avec le moment d'accès, le GOP mérite une inspection prioritaire.

## Calculer une grandeur attendue

Par exemple, si la fréquence d'images est de 25, un point d'accès indépendant approprié est défini toutes les 50 images, avec un intervalle d'environ deux secondes. Cela ne constitue pas une garantie du temps réel passé au premier écran, et la mise en cache du joueur, les retransmissions réseau et la disponibilité des jeux de paramètres peuvent modifier les résultats. Le raccourcissement de l'intervalle peut également augmenter la surcharge du débit binaire.

## Conserver les conditions de qualité d'image avant de tirer des conclusions

Correction de la même scène de mouvement et comparaison du premier retard d'écran, du débit binaire réel et des artefacts de compression après avoir modifié l'intervalle. Lors de la diffusion d'aperçus en direct par rapport aux archives à long terme, différentes stratégies d'encodage peuvent être utilisées pour les deux utilisations.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)
- [Document ffprobe de FFmpeg](https://ffmpeg.org/ffprobe.html)

## Questions connexes

- [Pourquoi un NPU Rockchip peut afficher 30 images/s avec du retard](/fr/articles/rockchip-npu-fps-latency-queue/)
- [Une vidéo 4K est fluide sur Orange Pi, l’autre saccade : comparer les flux](/fr/articles/orange-pi-4k-codec-profile-limit/)
