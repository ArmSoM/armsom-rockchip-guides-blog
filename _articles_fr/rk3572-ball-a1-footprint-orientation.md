---
title: Où se trouve la bille A1 du RK3572 sur l’empreinte du circuit imprimé ?
description: Lire les vues du boîtier dans la fiche V1.0 et vérifier l’orientation avant assemblage.
excerpt: Lire les vues du boîtier dans la fiche V1.0 et vérifier l’orientation avant assemblage.
translation_key: rk3572-ball-a1-footprint-orientation
slug: rk3572-ball-a1-footprint-orientation
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- RK3572
- BGA
- PCB
image: /assets/rk3572-datasheet/marking-top.webp
social_image: /assets/rk3572-datasheet/marking-top.webp
social_image_alt: Marquage du RK3572 et vue de dessus du boîtier dans la fiche constructeur
---

Le repère apparaît en bas à gauche sur l’illustration du marquage et A1 en haut à gauche sur la vue de dessus. Les dessins présentent deux orientations. Indiquer uniquement un coin dans le dossier de fabrication laisse donc une ambiguïté.

## Identifier le sens de lecture

La figure 2-1 décrit le marquage, la figure 2-2 le dessus du boîtier et la figure 2-3 le dessous, billes face au lecteur. Dans la vue de profil de la figure 2-4, A1 désigne une cote mécanique.

![Marquage du RK3572 et vue de dessus du boîtier dans la fiche constructeur](/assets/rk3572-datasheet/marking-top.webp)

## Comparer trois points dans la CAO

Repérer A1 sur une vue de dessus de la carte. Choisir dans la table de brochage deux signaux formant avec A1 un triangle asymétrique. Vérifier coordonnées, numéros de pastille et noms de réseau sur les trois points. Une seule correspondance laisse passer certaines symétries.

Les numéros de figures renvoient à la V1.0. Pour une bibliothèque V1.1 ou ultérieure, appliquer le même contrôle à trois points au dessin et au brochage de la révision cible, en consultant son historique.

![Vue côté billes et cotes de profil du RK3572](/assets/rk3572-datasheet/package-bottom-side.webp)

## Transmettre l’orientation au fabricant

Joindre le plan de montage côté composants avec le repère de la première bille et le fichier de placement. Préciser la rotation zéro par rapport au contour. Comparer avec une photo du composant avant de valider le premier assemblage.

## Références techniques et lectures complémentaires

- [Rockchip RK3572 Datasheet V1.0 (PDF) · Figures 2-1–2-4](https://blog.armsom.org/assets/rk3572-datasheet/RK3572-Datasheet-V1.0.pdf)
- [Fiche technique RK3572 V1.1: spécifications, interfaces et modifications de révision](/fr/articles/rk3572-datasheet-v10/)
