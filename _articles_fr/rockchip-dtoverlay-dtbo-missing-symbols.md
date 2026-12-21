---
title: Échec de fusion d’un DTBO Rockchip. Comment repérer le symbole manquant hors ligne ?
description: Pour transférer une configuration dtoverlay sur Sige5, copiez le DTB réellement chargé et le DTBO dans un répertoire de travail. Examinez les références avant la fusion.
excerpt: Pour transférer une configuration dtoverlay sur Sige5, copiez le DTB réellement chargé et le DTBO dans un répertoire de travail. Examinez les références avant la fusion.
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: La référence i2c3 doit être fournie par la base ou une surcouche antérieure.
---

## Lire les besoins de la surcouche

Si le périphérique vise `&i2c3`, la référence externe figure généralement dans `/__fixups__`. Listez les propriétés avec `fdtget`. Ce nœud peut manquer avec `target-path` en l’absence d’autres références externes.

## Vérifier les symboles exportés

Cherchez `i2c3` dans `/__symbols__`. Si seul `i2c2` apparaît, vérifiez le schéma, les broches et la révision avant de changer de contrôleur. Pour une cible nommée, vérifiez aussi la génération des symboles de la base avec `dtc -@`.

![La référence i2c3 doit être fournie par la base ou une surcouche antérieure.](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*La référence i2c3 doit être fournie par la base ou une surcouche antérieure.*

## Rejouer l’ordre de chargement

Adaptez les noms de fichiers sur un hôte équipé de dtc. Passez les surcouches à `fdtoverlay` dans l’ordre de démarrage. Une première surcouche peut fournir un symbole à la suivante. Vérifiez le chemin, le statut et les broches dans le résultat.

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

Si la seconde surcouche exige la première, utilisez le résultat de la première fusion comme nouvelle base et listez ses symboles. La différence entre les deux listes révèle les étiquettes fournies par la première surcouche.

**La fusion réussit mais le périphérique reste absent ?**

Comparez avec l’arbre actif. Si les nœuds correspondent, vérifiez la sélection du pilote et ses messages d’initialisation.

## Documentation et articles associés

- [ArmSoM Sige5 · Page produit](https://www.armsom.org/sige5) · [Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Porter les overlays du config.txt du Raspberry Pi vers Linux sur Rockchip](/fr/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
