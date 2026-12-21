---
title: 'Bords corrompus en NV12 sur Rockchip : vérifier le pas de ligne et le décalage UV'
description: La largeur visible d'une image n'est pas nécessairement égale à la distance entre deux lignes adjacentes en mémoire.
excerpt: La largeur visible d'une image n'est pas nécessairement égale à la distance entre deux lignes adjacentes en mémoire. La lecture des tampons vidéo Rockchip alignés comme une seule image continue et serrée peut entraîner un désalignement du côté droit ou des décalages du plan de couleur. Obtenez d’abord la mise en page à partir de l’interface du tampon de production, plutôt que de simplement la déduire de la taille de l’écran.
translation_key: rockchip-nv12-row-stride-green-frame
slug: rockchip-nv12-row-stride-green-frame
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

La lecture des tampons vidéo Rockchip alignés comme une seule image continue et serrée peut entraîner un désalignement du côté droit ou des décalages du plan de couleur. Obtenez d’abord la mise en page à partir de l’interface du tampon de production, plutôt que de simplement la déduire de la taille de l’écran.

## Regardez le désalignement avec un ensemble de nombres

Si l'image a une largeur de 1920 pixels et que chaque ligne du plan de luminosité de 8 bits occupe en réalité 2048 octets, alors la ligne suivante Y commence 2048 octets après la ligne précédente. L'incrémentation de 1920 entraîne 128 octets supplémentaires par ligne. Le point de départ des UV dépend également de la hauteur réelle attribuée, du décalage du plan et du tissu tampon.

## Réalisez un tableau comparatif bien présenté

Uniquement pour une entrée dont il est confirmé qu'elle est une disposition linéaire, copiez le Y visible ligne par ligne en fonction de la foulée réelle, puis copiez l'UV en fonction du descripteur. Vérifiez respectivement les deux séquences de chromaticité de NV12 et NV21. Les surfaces compressées ou modifiées doivent suivre un chemin de conversion prenant en charge leur format.

## Quelle image utiliser pour juger des différences

Enregistrez le descripteur original, la carte compacte convertie et le résultat de l'affichage à l'écran. Le graphique compact est correct mais s'affiche anormalement, et la portée se situe principalement dans le processus d'affichage ou d'importation ultérieur. Si le graphique compact est également anormal, revenez au format producteur et à la vérification du décalage du tampon.

## Champs enregistrés lorsque le NV12 linéaire lit des images
champ

| Champ | Que décider |
| --- | --- |
| Largeur et hauteur visibles | Plage d'affichage de l'image de sortie |
| Taille de pas de ligne de Y et UV | Combien d'octets sont déplacés vers la ligne suivante à chaque fois |
| Point de départ ou décalage du plan | Où lire les données colorimétriques |
| Identification de la disposition de la mémoire | Puis-je utiliser directement le CPU pour lire par ligne ? |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Exemples de MPP et de codecs Rockchip](https://github.com/rockchip-linux/mpp)
- [Interface et contraintes de la bibliothèque Rockchip](https://github.com/airockchip/librga)

## Questions connexes

- [Recadrer du NV12 avec Rockchip RGA quand la boîte commence sur un pixel impair](/fr/articles/rockchip-rga-crop-roi-alignment/)
- [Quand un pipeline zéro copie sur Rockchip peut-il restituer un DMA-BUF ?](/fr/articles/rockchip-dmabuf-buffer-lifetime/)
