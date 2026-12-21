---
title: Quelle taille occupent les DMA-BUF exportés ? Compter les inodes distincts sous Linux
description: Mesurer la taille logique des tampons partagés par la caméra et l’affichage.
excerpt: Mesurer la taille logique des tampons partagés par la caméra et l’affichage.
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: Un tampon de 4 Mio partagé et un objet de 2 Mio donnent un total logique de 6 Mio
---

Deux processus peuvent détenir le même tampon. Additionner les tailles par descripteur gonfle alors la somme. Fixer le périmètre et le moment du relevé, puis compter chaque objet exporté une fois.

## Identifier la vue fournie par le noyau

Avec CONFIG_DMABUF_SYSFS_STATS, /sys/kernel/dmabuf/buffers peut contenir un répertoire par inode. Lire size et exporter_name. En cas d’absence, vérifier la configuration et les droits. Une interface indisponible ne donne aucune mesure.

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![Un tampon de 4 Mio partagé et un objet de 2 Mio donnent un total logique de 6 Mio](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## Compter trois références

Deux processus référencent l’inode 410 de 4 Mio et l’inode 411 représente 2 Mio. Le total par référence donne 10 Mio ; les deux objets distincts donnent 6 Mio. Éviter d’associer les numéros d’inode entre redémarrages ou relevés éloignés.

L’exportateur indique l’origine des objets sans identifier tous les consommateurs. Si la caméra exporte huit objets et l’afficheur en importe trois, les deux vues peuvent légitimement indiquer des nombres différents.

## Comparer trois phases

Relever les tailles avant l’acquisition, pendant le flux et après l’arrêt. Regrouper par exportateur. Des objets peuvent disparaître pendant la lecture. La taille logique observée ne mesure ni la mémoire privée d’un processus, ni la résidence physique, ni l’espace CMA disponible.

## Références techniques et lectures complémentaires

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF: Débogueurs de mémoire, IOVA et utilisation maximale](/fr/articles/084-rockchip-linux-dmabuf/)
