---
title: Sur Sige5, pourquoi Armbian reste-t-il à 8 Gio après le passage à une grande microSD ?
description: Comparez la carte, la partition racine et ext4 dans cet ordre. Le premier écart important indique la limite à examiner.
excerpt: Comparez la carte, la partition racine et ext4 dans cet ordre. Le premier écart important indique la limite à examiner.
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: Dans cet exemple arrondi, l’écart principal se situe entre la carte et la partition.
---

## Identifier le bon support

Sur la Sige5, relevez avec `findmnt` la source du montage racine. Si elle indique un NVMe, df décrit un autre support. L’exemple suppose une partition ext4 simple. Ajoutez les niveaux intermédiaires en cas de chiffrement ou de LVM.

## Aligner les trois mesures

Avec une carte de 59,5 Gio, une partition de 8 Gio et un système de fichiers de 7,8 Gio, la majeure partie reste en dehors de la partition. Vérifiez si un espace libre la suit immédiatement. Si la partition atteint déjà 58 Gio et ext4 reste à 7,8 Gio, examinez l’extension d’ext4.

Utilisez les mêmes unités. Une carte de 64 Go représente environ 59,6 Gio. Cette conversion ne suffit pas à expliquer les 8 Gio de la racine. Comparez la colonne SIZE de `lsblk` au total de df, tous deux en octets.

![Dans cet exemple arrondi, l’écart principal se situe entre la carte et la partition.](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*Dans cet exemple arrondi, l’écart principal se situe entre la carte et la partition.*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## Conserver les limites avant intervention

Sauvegardez les données, les secteurs de début et de fin et la source du montage. `resize2fs` agit sur le système de fichiers. Étendre la partition jusqu’au bout de la carte risquerait d’écraser une partition de récupération. Suivez la procédure de l’image, puis répétez le relevé.

**Pourquoi Avail est-il très inférieur à Size ?**

Vérifiez Used et les blocs réservés. Comparez les capacités totales pour juger de l’extension. Les journaux et les fichiers applicatifs réduisent aussi l’espace libre.

## Documentation et articles associés

- [ArmSoM Sige5 · Page produit](https://www.armsom.org/sige5) · [Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Sur quel support Armbian fonctionne-t-il réellement sur l’ArmSoM Sige5 ?](/fr/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
