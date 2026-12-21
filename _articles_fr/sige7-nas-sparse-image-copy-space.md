---
title: NAS sur Sige7. Pourquoi une image identique occupe-t-elle 6 Gio de plus ?
description: Sur un ArmSoM Sige7, deux images disque peuvent restituer les mêmes octets et occuper des espaces différents. GNU du permet de comparer longueur et allocation.
excerpt: Sur un ArmSoM Sige7, deux images disque peuvent restituer les mêmes octets et occuper des espaces différents. GNU du permet de comparer longueur et allocation.
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: Les deux images ont une longueur de 8 Gio. La copie occupe 6 Gio de plus.
---

## Figer les données

Suspendez les écritures ou utilisez un instantané cohérent. L’exemple compare `disk.img` et `/mnt/backup/disk.img`. Un partage réseau peut modifier le nombre de blocs annoncé au client. Si possible, reprenez les mesures directement sur le système de fichiers du NAS.

## Interpréter les 8 Gio et les 2 Gio

Les trous d’un fichier creux se lisent comme des zéros et ne consomment généralement aucun bloc de données. Prenons une image de 8 Gio qui occupe 2 Gio. Si la copie matérialise les trous en écrivant des zéros, la destination peut occuper 8 Gio et conserver la même empreinte SHA-256.

![Les deux images ont une longueur de 8 Gio. La copie occupe 6 Gio de plus.](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*Les deux images ont une longueur de 8 Gio. La copie occupe 6 Gio de plus.*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## Tester une restauration

Si la destination accepte les fichiers creux, essayez GNU `cp --sparse=always` avec un nouveau nom de fichier. Revérifiez tailles et empreintes. Avant la migration complète, restaurez un exemplaire dans un environnement isolé et contrôlez la table des partitions et les fichiers essentiels.

Pour le premier essai, prévoyez la place d’une copie entièrement déployée. Avec 5 Gio libres, la copie d’une image de 8 Gio peut échouer en cours de route même si elle n’occupe que 2 Gio à la source.

**L’écart correspond-il exactement aux trous ?**

La compression, les blocs partagés et la granularité d’allocation jouent aussi. Une seule mesure de du ne permet pas de prédire l’espace récupéré en supprimant un instantané.

## Documentation et articles associés

- [ArmSoM Sige7 · Page produit](https://www.armsom.org/sige7) · [Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7](/fr/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
