---
title: Le RK3572 peut-il enregistrer en 8K puisqu’il décode la 8K ?
description: Pour un projet ArmSoM Zero5, distinguez entrée et sortie. Rockchip indique 7680×4320 à 30 i/s en décodage H.265, VP9, AVS2 et AV1. L’encodage vidéo H.264 et H.265 est donné pour 4096×2304 à 30 i/s.
excerpt: Pour un projet ArmSoM Zero5, distinguez entrée et sortie. Rockchip indique 7680×4320 à 30 i/s en décodage H.265, VP9, AVS2 et AV1. L’encodage vidéo H.264 et H.265 est donné pour 4096×2304 à 30 i/s.
translation_key: rk3572-8k-decode-recording-budget
slug: rk3572-8k-decode-recording-budget
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products: []
tags:
- RK3572
- Zero5
- H.265
image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image_alt: Les limites du RK3572 dépendent du sens de traitement et du format.
---

## Tracer le parcours

La lecture sollicite le décodeur. La compression des images brutes exige un encodeur. Un flux H.265 déjà compressé peut parfois être enregistré en changeant simplement de conteneur. Évaluez alors le réseau et le stockage.

## Examiner un échantillon

Sur le PC, relevez avec `ffprobe` le codec, le profil, le format de pixels et la cadence moyenne. La ligne H.265 ne couvre pas un fichier H.264 en 8K. Le décodage H.264 est donné pour 3840×2160 à 60 i/s, avec une condition distincte pour les flux simples.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate \
  -of default=noprint_wrappers=1 sample.mp4
```

![Les limites du RK3572 dépendent du sens de traitement et du format.](/assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp)

*Les limites du RK3572 dépendent du sens de traitement et du format.*

## Dimensionner le stockage

À 80 Mbit/s, comptez environ 36 Go par heure hors audio, conteneur et marge. Pour incruster l’heure ou redimensionner, mesurez chaque étape, puis surveillez les pertes d’images et la température en charge combinée.

Si seul votre lecteur doit afficher l’heure, ajoutez-la à la lecture et conservez le flux original. Pour rendre l’heure visible dans chaque image exportée sur tout lecteur, prévoyez le rendu et le codage. Sur le moniteur, les deux exigences se ressemblent.

**Le JPEG confirme-t-il l’enregistrement 8K ?**

Le JPEG a ses propres mesures. Vérifiez connecteurs, pilotes et débit soutenu sur une révision de Zero5 et une image précises.

## Documentation et articles associés

- RK3572 Multimedia Codec Benchmark V1.0.0 · RK-FB-SF-053 · p. 3–4
- [RK3572 : 8 nm, huit cœurs et 4 TOPS d’IA — ArmSoM prépare une carte au format Zero](/fr/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM · RK3572 Linux](https://www.armsom.org/post/rk3572-linux-support-status)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
