---
title: UFS sur RK3576. Pourquoi la capacité du YMUS9B2TE3A2C1 paraît-elle huit fois trop grande ?
description: Sur une carte sur mesure, lisez d’abord les octets de l’unité logique avec blockdev --getsize64. Multiplier --getsz par 4096 peut gonfler le résultat d’un facteur huit.
excerpt: Sur une carte sur mesure, lisez d’abord les octets de l’unité logique avec blockdev --getsize64. Multiplier --getsz par 4096 peut gonfler le résultat d’un facteur huit.
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: Les deux unités de comptage conduisent au même nombre d’octets.
---

## Retrouver le composant sous Linux

Rockchip indique 256 Go pour cette référence. Vérifiez la nomenclature de montage, puis identifiez le LUN utilisateur par le journal de démarrage et l’adresse SCSI. Contrôlez séparément le stockage réellement monté sur chaque modèle de carte.

## Compter la même capacité de deux façons

Supposons que `--getsz` donne 500 000 000 et `--getss` 4096. Le premier compte des unités fixes de 512 octets, le second indique la taille du secteur logique. On obtient 256 000 000 000 octets, soit environ 238,42 Gio ou 62 500 000 blocs de 4 Kio.

![Les deux unités de comptage conduisent au même nombre d’octets.](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*Les deux unités de comptage conduisent au même nombre d’octets.*

## Conserver les octets dans le relevé

Saisissez le chemin du LUN entier. Comparez `--getsz` × 512 à `--getsize64`. Relevez séparément la partition, le système de fichiers et l’espace libre.

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

Ajoutez un contrôle à la fiche de réception. Divisez les octets par la taille du secteur logique pour retrouver le nombre de blocs logiques. Le produit inverse doit restituer le total initial. Un facteur huit exact invite à vérifier les unités de la formule.

**Chaque pièce de 256 Go doit-elle donner ce total ?**

Les nombres sont arrondis pour l’exercice. Vérifiez l’espace utilisateur, les autres LUN et les réserves dans la configuration du lot.

## Documentation et articles associés

- [YMUS9B2TE3A2C1 et YMUS9B4TF2D1C1 sur RK3576 : quelles alimentations pour ces deux UFS ?](/fr/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS Liste de fournisseurs approuvée : RK3576 Référence de sélection d'appareils](/fr/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
