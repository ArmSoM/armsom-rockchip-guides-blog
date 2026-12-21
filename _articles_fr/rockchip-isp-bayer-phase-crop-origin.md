---
title: 'Caméra Rockchip : pourquoi les couleurs changent-elles après le retrait d’une colonne ?'
description: Reconstituez la matrice de Bayer à partir du premier pixel RAW conservé avant de régler l’ISP.
excerpt: Reconstituez la matrice de Bayer à partir du premier pixel RAW conservé avant de régler l’ISP.
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: À partir de RGGB, un décalage d’un pixel vers la droite ou vers le bas donne deux matrices différentes.
---

## Situer le recadrage

Avec le même capteur, la même exposition et le même éclairage, comparez deux petites images RAW dont les origines diffèrent d’une colonne. Vérifiez que le recadrage précède le dématriçage. Une coupe ultérieure dans du RGB ou du YUV ne change pas la matrice vue en amont.

## Reconstituer les quatre pixels

Si les deux premières lignes commencent par RG et GB, le retrait de la première colonne les fait commencer par GR et BG, soit GRBG. Enlever seulement la première ligne donne GBRG ; décaler les deux axes d’un pixel donne BGGR. Des images de mêmes dimensions peuvent donc avoir des phases différentes.

![À partir de RGGB, un décalage d’un pixel vers la droite ou vers le bas donne deux matrices différentes.](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*À partir de RGGB, un décalage d’un pixel vers la droite ou vers le bas donne deux matrices différentes.*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## Lire le résultat accepté

Relevez les symétries du capteur, le code media-bus, le rectangle accepté et le format transmis en aval. Le pilote peut arrondir l’origine à une coordonnée paire ou ajuster le code déclaré. Utilisez la valeur relue. Si la phase concorde, examinez séparément la balance des blancs et la matrice de couleur.

Comme témoin, recadrez la même source RGGB depuis (2,2). Sans symétrie ni mise à l’échelle, ces deux décalages pairs restituent la phase d’origine. Comparez ce cas à (1,0).

**Comment vérifier l’effet du recadrage sur une seule image RGGB enregistrée ?**

Extrayez quatre fenêtres de même taille, d’origines (0,0), (1,0), (0,1) et (1,1), puis appliquez le même traitement à chacune. Avec x en première coordonnée, les premiers blocs 2×2 suivent respectivement les motifs RGGB, GRBG, GBRG et BGGR.

## Sources et lectures complémentaires

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC: Flux de données produit, développement d'applications, API complètes et paramètres ini](/fr/articles/173-rockchip-linux-rkipc/)
