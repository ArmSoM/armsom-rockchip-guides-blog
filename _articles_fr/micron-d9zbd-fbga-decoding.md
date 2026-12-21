---
title: Quelle mémoire porte le marquage D9ZBD sur une carte RK3566 ?
description: Retrouver la référence Micron, calculer la capacité par boîtier et interpréter la note 11 de la liste DDR de Rockchip.
excerpt: Retrouver la référence Micron, calculer la capacité par boîtier et interpréter la note 11 de la liste DDR de Rockchip.
translation_key: micron-d9zbd-fbga-decoding
slug: micron-d9zbd-fbga-decoding
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- Micron
- D9ZBD
- DDR
- RK3566
image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp
social_image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding-share.webp
social_image_alt: Du marquage D9ZBD à la référence et à la qualification RK3566
---

Cinq caractères sont lisibles sur la puce, alors que le bon de commande porte une longue référence. Photographiez le dessus du boîtier. Consignez séparément le marquage, la référence de commande et la qualification pour le SoC visé. D9ZBD seul ne donne pas la capacité de la carte.

## Identifier le boîtier

Saisissez D9ZBD dans le décodeur FBGA de Micron, puis comparez avec la ligne MT53E512M32D4NQ-053 RS WT:F de la liste DDR Rockchip. Elle indique 200 billes et une organisation 512M×32. Les 16 Gbit correspondent à environ 2 Gio par boîtier après division par huit. Pour connaître la mémoire totale, vérifiez les composants peuplés et leur contribution à l’espace adressable.

![Du marquage D9ZBD à la référence et à la qualification RK3566](/assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp)

## Lire la qualification du RK3566

Le type est donné pour LPDDR4/LPDDR4X, tandis que la colonne RK3566 porte T/A [11]. Cette note limite la qualification au mode LPDDR4 avec VDDQ à 1,1 V. Elle ne garantit pas la stabilité en LPDDR4X à 0,6 V. Une case vide pour un autre SoC ne vaut pas qualification.

Exemple : la nomenclature annonce 4 Gio, mais la photo ne montre qu’un D9ZBD. Examiner le verso, les repères de placement et le schéma avant de signaler une erreur. Densité d’un boîtier, capacité montée et mémoire accessible à Linux sont trois grandeurs distinctes.

## Documenter une substitution

Réunissez la photo, la référence décodée, la colonne du SoC et la note dans le dossier de validation. Joignez le schéma et la nomenclature de la révision concernée. Si un suffixe manque ou si VDDQ diffère sur le schéma, consultez les documents du fabricant avant l’achat. Un marquage seul ne justifie pas de modifier l’alimentation d’une carte assemblée.

## Références techniques et lectures complémentaires

- [Micron · FBGA Parts Decoder](https://www.micron.com/sales-support/design-tools/fbga-parts-decoder)
- [Liste des fournisseurs approuvés par Rockchip DDR : matrice de compatibilité complète](/fr/articles/025-rockchip-ddr-avl/)
