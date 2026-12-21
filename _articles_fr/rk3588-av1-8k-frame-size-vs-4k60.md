---
title: Le RK3588 décode-t-il l’AV1 en 8K ? Comprendre la mention 4K60
description: Pour un lecteur sur Sige7 ou AIM7, distinguez dimensions et cadence. Le tableau Rockchip V1.5.0 indique 3840×2160 à 60 images/s pour l’AV1.
excerpt: Pour un lecteur sur Sige7 ou AIM7, distinguez dimensions et cadence. Le tableau Rockchip V1.5.0 indique 3840×2160 à 60 images/s pour l’AV1.
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige7
- AIM7
tags:
- RK3588
- AV1
- HEVC
image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image_alt: Les dimensions AV1 et les cadences AV1 et HEVC correspondent à des limites distinctes.
---

## Préciser le codec et le sens

Les dimensions AV1 atteignent 7680×4320. À cette résolution, le tableau H.265 annonce 60 images/s en décodage et 30 en encodage. Une image 8K contient quatre fois plus de pixels qu’une image 4K. Ce rapport seul ne prédit pas le débit AV1.

## Examiner le fichier

Relevez avec `ffprobe` le codec, le profil, les dimensions, le format de pixels et la cadence moyenne du premier flux vidéo. Une valeur `avg_frame_rate` de 60/1 décrit le fichier. Mesurez séparément les images décodées. Notez tout débit indisponible comme inconnu.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![Les dimensions AV1 et les cadences AV1 et HEVC correspondent à des limites distinctes.](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*Les dimensions AV1 et les cadences AV1 et HEVC correspondent à des limites distinctes.*

## Réaliser deux passages

Confirmez le décodeur matériel dans le journal. Après préchauffage, comptez les images décodées en 60 secondes sur un fichier local. Répétez avec mise à l’échelle, composition et affichage. Notez les pertes et le mode écran. Si seul le second essai échoue, examinez les copies, le rendu et le rafraîchissement.

À 60 images/s constantes, une minute représente environ 3 600 images. Pour 3 600 images décodées et 3 420 images distinctes affichées, l’écart est de 5 %. Les fenêtres doivent coïncider, sans saut volontaire.

**Un passage en MP4 suffit-il ?**

Changer de conteneur conserve le codec. Vérifiez démultiplexage et horodatage. Pour du 8K60, testez toute la chaîne avec les contenus prévus.

## Documentation et articles associés

- Rockchip · RK3588 Multimedia Codec Benchmark V1.5.0 · RK-FB-SF-015 · p. 8–9, 11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Documentation matérielle](https://docs.armsom.org/armsom-aim7)
- [Pipelines d'encodage et de décodage vidéo matériels pour Rockchip Linux](/fr/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
