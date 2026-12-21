---
title: Pochoir RK3588 de 0,10 à 0,12 mm. Quelle quantité de pâte en plus ?
description: À surface constante, une épaisseur accrue de 20 % augmente le volume théorique de 20 %. Sur une carte RK3588 comme la Sige7, mesurez le dépôt réel sur un premier tirage.
excerpt: À surface constante, une épaisseur accrue de 20 % augmente le volume théorique de 20 %. Sur une carte RK3588 comme la Sige7, mesurez le dépôt réel sur un premier tirage.
translation_key: rk3588-stencil-paste-transfer-spi
slug: rk3588-stencil-paste-transfer-spi
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- Sige7
tags:
- RK3588
- BGA
- SMT
image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image_alt: Coter séparément largeur, rayon et épaisseur.
---

## Lever l’ambiguïté du plan

La recommandation décrit un carré arrondi mais emploie « diamètre » pour 0,325 à 0,350 mm. Cotez la largeur entre côtés w, le rayon r et l’épaisseur locale t. Ici w désigne la largeur. Confirmez avec le fabricant et cotez séparément cuivre et masque.

## Calculer les deux volumes

Avec w = 0,325 mm et r = 0,05 mm, la surface retirée aux coins vaut quatre petits carrés moins un disque. Il reste environ 0,10348 mm². Les deux épaisseurs donnent 0,01035 et 0,01242 mm³.

```text
A = w² − (4 − π) × r²
V = A × t
V(0.12) / V(0.10) = 1.20
```

![Coter séparément largeur, rayon et épaisseur.](/assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp)

*Coter séparément largeur, rayon et épaisseur.*

## Contrôler les dépôts

Le guide recommande découpe laser et électropolissage. Envisagez un pochoir à étages. Gardez pâte, raclette et séparation constantes. Comparez par inspection SPI le volume, le décalage et la dispersion au centre et aux bords du BGA. Divisez le volume déposé par celui de l’ouverture pour mesurer le transfert.

Avec deux mesures fictives de 0,0090 mm³, le rendement passe d’environ 87 % à 72 % entre le pochoir mince et le plus épais. Conservez les mesures par plage pour que la moyenne ne masque pas une rangée insuffisamment chargée.

**Le volume mesuré reste identique ?**

Vérifiez épaisseur, obstruction et démoulage. Le rendement de transfert a baissé. Vérifiez aussi les composants voisins à pas fin.

## Documentation et articles associés

- RK3588 钢网制作推荐 · p. 1
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [Montage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson](/fr/articles/rk3588-assembly-storage-design/)
