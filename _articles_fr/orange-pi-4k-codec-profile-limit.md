---
title: 'Une vidéo 4K est fluide sur Orange Pi, l’autre saccade : comparer les flux'
description: « 4K » décrit la taille des pixels et ne détermine pas le type de codage, la profondeur de bits, le format de chrominance, la fréquence d'images ou le débit binaire de crête.
excerpt: « 4K » décrit la taille des pixels et ne détermine pas le type de codage, la profondeur de bits, le format de chrominance, la fréquence d'images ou le débit binaire de crête. Deux vidéos de même taille peuvent exercer des pressions complètement différentes sur le matériel et les lecteurs. Pour créer un terminal de lecture Orange Pi ou ArmSoM, créez d'abord une carte de données de flux pour le fichier défaillant.
translation_key: orange-pi-4k-codec-profile-limit
slug: orange-pi-4k-codec-profile-limit
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Deux vidéos de même taille peuvent exercer des pressions complètement différentes sur le matériel et les lecteurs. Pour créer un terminal de lecture Orange Pi ou ArmSoM, créez d'abord une carte de données de flux pour le fichier défaillant.

## Lire les informations sur les médias

Utilisez ffprobe pour afficher des champs tels que codec_name, profil, pix_fmt, fréquence d'images, taille, etc., et enregistrer des conteneurs et des pistes audio. Sélectionnez un fichier lisible à comparer côte à côte. Si l’un est en 8 bits 4:2:0 et l’autre avec une profondeur de bits plus élevée ou un format de chrominance différent, vous devez vérifier les capacités de décodage exactes et les chemins logiciels.

## Distinguer décomposition et immobilité d'affichage

Utilisez les informations de diagnostic du lecteur cible pour confirmer si la solution difficile est réellement sélectionnée, puis vérifiez respectivement les images décodées, les images perdues et le taux de rafraîchissement de sortie d'affichage. Lorsque la lecture LAN est bloquée, utilisez le même fichier pour retester localement afin de réduire les interférences de la gigue du réseau.

## Réaliser une collection de tests de cinémathèque

Collectez de courts échantillons de différents encodages, fréquences d'images, profondeurs de bits et pistes audio à partir de sources réelles, et enregistrez le temps de démarrage et les performances de lecture continue pour chaque combinaison. Il est plus facile de décrire les combinaisons spécifiques qui ont été approuvées qu'une déclaration générale indiquant "prend en charge toutes les vidéos 4K".

## Lire les paramètres vidéo des deux échantillons respectivement

~~~sh
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,profile,pix_fmt,width,height,avg_frame_rate -of default=noprint_wrappers=1 sample.mp4
~~~

Remplacez sample.mp4 par votre propre fichier de test.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Document ffprobe de FFmpeg](https://ffmpeg.org/ffprobe.html)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)
- [Configuration officielle au niveau de la carte Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Questions connexes

- [Du son mais aucune image sur Rockchip Android : suivre la sortie MediaCodec](/fr/articles/rockchip-android-mediacodec-output-surface/)
- [Mesurer l’effet du GOP sur l’arrivée de la première image d’une caméra Rockchip](/fr/articles/rockchip-rtsp-first-picture-gop/)
