---
title: Pourquoi 3 Gio de LPDDR3 peuvent apparaître comme 2 Gio au démarrage
description: Deux rangs de 32 bits peuvent avoir des organisations internes différentes. Un exemple de substitution LPDDR3 permet de retrouver le gibioctet manquant.
excerpt: Deux rangs de 32 bits peuvent avoir des organisations internes différentes. Un exemple de substitution LPDDR3 permet de retrouver le gibioctet manquant.
translation_key: lpddr3-chip-select-column-capacity
slug: lpddr3-chip-select-column-capacity
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: production
products:
- CM5
tags:
- LPDDR3
- DDR
- AVL
image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image_alt: L’adressage commun réduit uniquement la capacité de CS0.
---

## Repérer le premier écart

Comparez les traces d’initialisation DDR, la capacité du chargeur et la mémoire utilisable sous Linux. Si les deux premières indiquent 3 Gio, vérifiez les plages et réservations de l’arbre de périphériques. Si la perte est immédiate, examinez l’organisation interne et les paramètres de calibration.

## Calculer chaque rang

CS0 réunit deux dés de 8 Gib en x16, soit 2 Gio. CS1 utilise un dé de 8 Gib en x32, soit 1 Gio. Les deux fournissent 32 bits de données. Dans cet exemple, CS0 demande les adresses de colonne C0 à C10 et CS1 seulement C0 à C9.

```text
CS0   2 × 8 Gib / 8 = 2 GiB
CS1   1 × 8 Gib / 8 = 1 GiB

CS0   2 GiB × 2¹⁰ / 2¹¹ = 1 GiB
CS1   1 GiB × 2¹⁰ / 2¹⁰ = 1 GiB
```

![L’adressage commun réduit uniquement la capacité de CS0.](/assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp)

*L’adressage commun réduit uniquement la capacité de CS0.*

## Expliquer la perte sur CS0

En limitant les deux rangs à C0–C9, CS0 perd un bit et la moitié de ses colonnes accessibles. CS1 utilisait déjà dix bits et conserve sa capacité. Il reste deux fois 1 Gio. Ce cas particulier illustre une réduction de capacité possible.

Pour un module comme le CM5, consultez la fiche mémoire et le code de commande. Cet exemple LPDDR3 décrit une conception distincte et ne représente pas le montage du CM5.

**Peut-on valider la substitution à 2 Gio ?**

Confirmez référence, géométrie, plateforme et version d’initialisation avec le fabricant. Testez adressage complet, température, démarrages à froid et changements de fréquence. Pour un module assemblé, vérifiez sa référence exacte.

## Documentation et articles associés

- Rockchip · Special DDR Components V1.2.0 · RK-SM-YF-C59 · p. 4, 7–8, 17
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [Liste des fournisseurs approuvés par Rockchip DDR : matrice de compatibilité complète](/fr/articles/025-rockchip-ddr-avl/)
