---
title: DSMAudio sur RK3506 sature à fort volume. Comment calculer le pont RC ?
description: Une résistance du pont agit à la fois sur le niveau de l’amplificateur et sur la fréquence de coupure. Estimons les deux avec l’exemple RK3506G.
excerpt: Une résistance du pont agit à la fois sur le niveau de l’amplificateur et sur la fréquence de coupure. Estimons les deux avec l’exemple RK3506G.
translation_key: rk3506-dsmaudio-rc-divider-clipping
slug: rk3506-dsmaudio-rc-divider-clipping
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Forge1
tags:
- RK3506G
- DSMAudio
- RC
image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image_alt: Sur une branche, R2 détermine à la fois l’atténuation et la constante de temps.
---

## Localiser le premier écrêtage

Vérifiez les sorties différentielles DSM et le filtre de reconstruction. Augmentez progressivement une sinusoïde faible et comparez le signal différentiel filtré à la sortie de l’amplificateur. Utilisez partout des valeurs crête à crête, sans mélanger Vrms et Vpp. La Forge1 emploie un RK3506J, vérifiez son schéma séparément.

## Intégrer le pont au filtre

Modélisez une branche avec R1 en série, puis R2 et C en parallèle vers la référence. Supposons une entrée à haute impédance. Avec 5,6 kΩ, 1 kΩ et 5,6 nF, le gain en basse fréquence vaut environ 0,152. Le condensateur voit environ 848 Ω.

```text
A = R2 / (R1 + R2) = 1 / 6.6
R_eq = (R1 × R2) / (R1 + R2) ≈ 848 Ω
f_c = 1 / (2π × R_eq × C) ≈ 33.5 kHz
```

![Sur une branche, R2 détermine à la fois l’atténuation et la constante de temps.](/assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp)

*Sur une branche, R2 détermine à la fois l’atténuation et la constante de temps.*

## Mesurer en charge

Une entrée équivalente de 3,3 Vpp sur cette branche donne environ 0,50 Vpp et une coupure proche de 33,5 kHz. Intégrez la charge réelle en parallèle. Équilibrez les branches, contrôlez excursion différentielle et mode commun, puis balayez les fréquences.

Doubler la capacité à 11,2 nF ramène la coupure théorique de 33,5 à 16,75 kHz environ. Cela modifie les aigus, mais peu la surcharge dans le grave.

**Un condensateur plus gros suffit-il ?**

Il abaisse la coupure et change peu le gain dans le grave. Vérifiez d’abord la marge en entrée de l’amplificateur.

## Documentation et articles associés

- Rockchip · DSMAudio Interface Circuit Design V1.2 · 2026-03-03 · p. 7–9
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Documentation matérielle](https://docs.armsom.org/armsom-forge1)
- [Conception audio RK3506: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
