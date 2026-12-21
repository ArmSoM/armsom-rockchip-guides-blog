---
title: "Quelle résolution H.265 le RK3568 peut-il encoder ? Vérifier le 1080p60 avec 600 images"
description: "Rockchip annonce un encodage HEVC en 1080p60. Testez votre image Linux avec un nombre d’images connu et recomptez les images du fichier produit."
excerpt: "Rockchip annonce un encodage HEVC en 1080p60. Testez votre image Linux avec un nombre d’images connu et recomptez les images du fichier produit."
translation_key: "rk3568-hevc-encoder-verification"
slug: "rk3568-hevc-encoder-verification"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "media"
products: ["Sige3"]
tags: ["RK3568", "H.265", "GStreamer", "MPP"]
image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image_alt: "Schéma fonctionnel Rockchip du RK3568 et de ses unités vidéo"
---

**Rockchip spécifie un encodage matériel H.265 à 1920 × 1080 et 60 images par seconde sur le RK3568.** La mention 4K60 de la même page concerne le décodage. Pour un enregistreur, la capture, l’encodeur et le stockage doivent tenir la cadence ensemble. Voici comment vérifier votre configuration à partir de la spécification du constructeur. [Spécifications Rockchip du RK3568](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html)

![Schéma fonctionnel Rockchip du RK3568 et de ses unités vidéo](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

## Compter les images encodées

Sur une image Linux équipée du greffon GStreamer MPP de Rockchip, lancez `gst-inspect-1.0 mpph265enc`. Relevez la version du greffon et les formats d’entrée acceptés. Si l’élément manque, vérifiez la prise en charge de l’encodeur matériel dans l’image. Un encodeur logiciel mesurerait une autre chaîne. [Rockchip MPP](https://github.com/rockchip-linux/mpp)

Utilisez un répertoire accessible en écriture, avec assez d’espace libre, et un nom de sortie neuf à chaque essai. La source cadencée fournit 600 images NV12 à 60 images/s nominales, soit environ dix secondes d’entrée.

```bash
time gst-launch-1.0 -e videotestsrc is-live=true num-buffers=600 \
  ! 'video/x-raw,format=NV12,width=1920,height=1080,framerate=60/1' \
  ! mpph265enc ! h265parse ! mp4mux ! filesink location=test-1080p60.mp4
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames,duration \
  -of default=noprint_wrappers=1 test-1080p60.mp4
```

Vérifiez `hevc`, la taille 1920×1080 et le décompte de 600 images. Comparez la durée du flux au temps réellement écoulé. Un fichier marqué 60 images/s dont la production dépasse largement dix secondes mérite une analyse. La source synthétique sollicite aussi le processeur. Conservez sa charge et les avertissements GStreamer.

## Recommencer avec la caméra et le stockage du produit

Remplacez la source synthétique par votre chaîne de capture fonctionnelle et relevez le format et la cadence négociés. Écrivez sur le support prévu et prolongez l’essai jusqu’à stabilisation de la température. Comparez nombres d’images en entrée et en sortie, durée écoulée et erreurs de stockage. Ajoutez l’aperçu ou l’inférence en dernier, en répétant la mesure après chaque changement pour localiser les pertes d’images. [Guide matériel du Sige3](https://docs.armsom.org/armsom-sige3) · [Guide de la fiche technique RK3568](/fr/articles/rk3568-datasheet-v12/)
