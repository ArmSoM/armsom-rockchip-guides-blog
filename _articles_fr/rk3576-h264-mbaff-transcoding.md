---
title: Le RK3576 lit le H.264 mais ne peut pas le réencoder en MBAFF
description: Pour archiver sur Sige5 ou CM5, demandez si le client exige le flux codé original ou simplement une image correcte. Le traitement en dépend.
excerpt: Pour archiver sur Sige5 ou CM5, demandez si le client exige le flux codé original ou simplement une image correcte. Le traitement en dépend.
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM5
- Sige5
tags:
- RK3576
- H.264
- MBAFF
image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image_alt: Décoder, conserver le flux et réencoder exigent des fonctions différentes.
---

## Distinguer décodeur et encodeur

La fiche RK3576 indique le MBAFF en décodage H.264 et l’exclut en encodage. Le MBAFF permet de choisir un codage par image ou par champ pour chaque paire de macroblocs. La lecture valide uniquement l’entrée.

## Examiner les paramètres de séquence

Les commandes examinent la première piste vidéo. `ffprobe` indique notamment l’ordre des champs. Avec `trace_headers`, la seconde commande affiche les indicateurs SPS. Si `frame_mbs_only_flag` vaut 1, le second est absent. Les valeurs respectives 0 et 1 autorisent le MBAFF. Vérifiez son usage effectif au niveau des images.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![Décoder, conserver le flux et réencoder exigent des fonctions différentes.](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*Décoder, conserver le flux et réencoder exigent des fonctions différentes.*

## Choisir selon le livrable

Pour changer de conteneur, essayez la copie du flux si le format cible l’accepte. Pour redimensionner ou incruster, envisagez un désentrelacement vers une sortie progressive selon le cahier des charges. Sur un panoramique horizontal, vérifiez peignes, fluidité, cadence et synchronisation audio.

La commande échantillonne le début du flux. Si la sortie est vide, retirez le dernier grep et vérifiez la présence du filtre et le format H.264.

**Un nouvel encodage MBAFF est imposé ?**

Choisissez un encodeur explicitement compatible et vérifiez les en-têtes produits. Tranchez ce point avant de retenir une chaîne matérielle.

## Documentation et articles associés

- Rockchip · RK3576 Multimedia Codec Benchmark V1.2.0 · RK-FB-SF-016 · p. 7, 9
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Pipelines d'encodage et de décodage vidéo matériels pour Rockchip Linux](/fr/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
