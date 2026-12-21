---
title: 'Deux images SquashFS ont des empreintes différentes : quels fichiers ont changé ?'
description: Comparer hors ligne les superblocs, les listes et les fichiers avant de conclure à une mise à jour applicative.
excerpt: Comparer hors ligne les superblocs, les listes et les fichiers avant de conclure à une mise à jour applicative.
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- SquashFS
- rootfs
- firmware
image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp
social_image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison-share.webp
social_image_alt: 'Trois niveaux de comparaison : image, métadonnées du répertoire et contenu du fichier'
---

Deux empreintes différentes attestent une différence entre les images compressées. Pour une revue de version, poser une question vérifiable : le fichier de version du système livré a-t-il changé ?

## Identifier le système de fichiers

Avec unsquashfs -s, relever compression, taille des blocs et informations de création de chaque image. Examiner ensuite chemins et permissions. Extraire d’abord le système de fichiers si la source est un disque complet, une image sparse Android ou un paquet OTA.

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![Trois niveaux de comparaison : image, métadonnées du répertoire et contenu du fichier](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## Comparer un fichier livré

Choisir un fichier ordinaire présent dans les deux listes. Avec -cat, calculer son empreinte sans monter l’image. Si etc/os-release est un lien symbolique, repérer sa cible. Contrôler l’état du pipeline : un flux vide produit lui aussi une empreinte plausible.

Confirmer que usr/lib/os-release figure dans les deux listes. À défaut, choisir l’exécutable d’un service ou un fichier de configuration connu, avec le même chemin relatif dans les deux images.

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## Rédiger le constat de livraison

Séparer empreinte globale, métadonnées et empreintes des fichiers vérifiés. Deux empreintes identiques établissent l’égalité du contenu de ce fichier. Vérifier séparément droits, liens, attributs étendus et autres configurations utiles à la recette.

## Références techniques et lectures complémentaires

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware: construire un paquet différentiel Rockchip OTA](/fr/articles/rockchip-tool-diff-firmware/)
