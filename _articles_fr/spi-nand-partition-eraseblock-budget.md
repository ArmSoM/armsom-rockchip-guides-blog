---
title: Une image de 15,5 Mio tient-elle dans une partition SPI NAND de 16 Mio ?
description: Avec des blocs d’effacement de 128 Kio et cinq blocs de réserve, l’exemple Rockchip laisse 15,375 Mio. Il manque un bloc.
excerpt: Avec des blocs d’effacement de 128 Kio et cinq blocs de réserve, l’exemple Rockchip laisse 15,375 Mio. Il manque un bloc.
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM1
tags:
- SPI NAND
- MTD
- UBI
image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image_alt: Sur 128 blocs, 123 restent disponibles. Il en faut 124 pour l’image.
---

## Lire la taille d’effacement

Sur une NAND SLC ou SPI NAND brute gérée par MTD, repérez la partition dans `/proc/mtd`. Remplacez `mtd0` par son identifiant. La valeur `erasesize` de sysfs est en octets. Ce calcul ne se transpose pas directement à l’eMMC ou à la SPI NOR.

## Compter les blocs entiers

Le guide propose trois à quatre blocs de réserve par partition. Au-delà de 10 Mo, le repère est de quatre blocs plus un pour cent du total. Son exemple retient cinq blocs pour 128. L’image demande 124 blocs, soit 129 avec la réserve, avant les frais du système de fichiers.

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![Sur 128 blocs, 123 restent disponibles. Il en faut 124 pour l’image.](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*Sur 128 blocs, 123 restent disponibles. Il en faut 124 pour l’image.*

## Contrôler la fin de la puce

Les quatre derniers blocs physiques de la puce accueillent la table globale des blocs défectueux. Terminez la dernière partition avant cette zone. Alignez les débuts de partition et prévoyez la croissance des images. Avec UBI, recalculez en blocs logiques disponibles.

Sur un projet CM1 personnalisé, confirmez la présence de NAND brute. Passer de 128 à 256 Kio par bloc laisse 64 blocs dans la même partition. Recalculez la réserve.

**Une écriture réussie suffit-elle pour la série ?**

Testez plusieurs répartitions de blocs défectueux avec les plus grandes images de mise à jour et de récupération.

## Documentation et articles associés

- Rockchip · Linux Flash Open Source Solution V3.22.0 · RK-KF-YF-314 · p. 17
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Documentation matérielle](https://docs.armsom.org/armsom-cm1)
- [Le compteur corrected_bits d’une NAND SPI augmente. Faut-il remplacer la mémoire ?](/fr/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
