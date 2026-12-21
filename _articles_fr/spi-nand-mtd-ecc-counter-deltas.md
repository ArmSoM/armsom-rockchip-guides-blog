---
title: Le compteur corrected_bits d’une NAND SPI augmente. Faut-il remplacer la mémoire ?
description: Lors de la qualification d’une puce W25N sous Linux, comparez trois relevés sur une même partition MTD.
excerpt: Lors de la qualification d’une puce W25N sous Linux, comparez trois relevés sur une même partition MTD.
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SPI NAND
- ECC
- MTD
image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image_alt: Sur cet intervalle MTD, seul le nombre de bits corrigés augmente, de six.
---

## Délimiter le périmètre

Rapprochez le nom dans /proc/mtd des champs name et type de mtdX. L’entrée voisine peut désigner une autre partition ou une autre puce. corrected_bits compte les bits corrigés, ecc_failures les événements ECC irrécupérables et bad_blocks les blocs défectueux.

## Encadrer une lecture

Pendant le même démarrage, notez la partition, la plage et le volume lus ainsi que les deux instants de mesure. Si corrected_bits passe de 17 à 23, que ecc_failures reste à zéro et bad_blocks à deux, six bits ont été corrigés sur l’intervalle. Les deux blocs étaient déjà comptés au départ.

![Sur cet intervalle MTD, seul le nombre de bits corrigés augmente, de six.](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*Sur cet intervalle MTD, seul le nombre de bits corrigés augmente, de six.*

```bash
cat /proc/mtd
m=/sys/class/mtd/mtd0
for key in name type corrected_bits ecc_failures bad_blocks; do
  if [ -r "$m/$key" ]; then
    printf '%s: ' "$key"
    cat "$m/$key"
  fi
done
```

## Quand approfondir

Si des erreurs irrécupérables apparaissent en même temps que des échecs de lecture, conservez les adresses, les journaux et la configuration du contrôleur. Vérifiez les exigences ECC de la référence exacte. Des lectures en arrière-plan peuvent contribuer au total. Ce compteur seul ne permet pas d’estimer la durée de vie restante.

Les six bits corrigés peuvent provenir de pages, de pas ECC ou de lectures différents. Pour évaluer la marge par rapport à la limite de correction par pas, il faut des mesures plus fines du contrôleur.

**Deux NAND ont corrigé six bits de plus. Laquelle est en meilleur état ?**

Consignez le volume lu. Si la carte A a lu 16 Mio et la carte B 128 Mio, les deux hausses correspondent à des charges différentes. Alignez la plage de lecture, le nombre de passages et la configuration ECC, puis comparez séparément les écarts des deux compteurs.

## Sources et lectures complémentaires

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Liste des fournisseurs approuvés par Rockchip Flash : SPI NOR, SPI NAND et SLC](/fr/articles/028-rockchip-flash-avl/)
