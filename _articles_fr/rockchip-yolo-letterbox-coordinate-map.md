---
title: Corriger le décalage des boîtes YOLO sur Rockchip après un redimensionnement letterbox
description: La catégorie de détection est correcte mais la trame est toujours trop haute ou trop basse.
excerpt: La catégorie de détection est correcte mais la trame est toujours trop haute ou trop basse. La raison courante est que le post-traitement oublie de soustraire les arêtes supplémentaires. Lors du réglage de YOLO sur la carte Rockchip, la taille de l'image originale, la taille mise à l'échelle et le remplissage réel sur quatre côtés doivent être enregistrés en même temps. La taille d'entrée du modèle à elle seule ne peut pas restaurer toutes les transformations.
translation_key: rockchip-yolo-letterbox-coordinate-map
slug: rockchip-yolo-letterbox-coordinate-map
lang: fr
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

La raison courante est que le post-traitement oublie de soustraire les arêtes supplémentaires. Lors du réglage de YOLO sur la carte Rockchip, la taille de l'image originale, la taille mise à l'échelle et le remplissage réel sur quatre côtés doivent être enregistrés en même temps. La taille d'entrée du modèle à elle seule ne peut pas restaurer toutes les transformations.

## Calculer un point central à la main

Échelle de 1 280 × 720 à 640 × 640, le facteur d'échelle est de 0,5 et l'image effective est de 640 × 360. Si vous souhaitez remplir les bords au centre, ajoutez 140 pixels en haut et en bas. Le point (320 320) dans l’entrée réseau revient à (640 360) dans l’image d’origine. La coordonnée verticale doit d'abord être réduite de 140 puis divisée par 0,5.

## Traitement de l'arrondi des images réelles

Si la nouvelle taille est un nombre impair, les bords supplémentaires supérieur et inférieur ou gauche et droit peuvent différer d'un pixel. Les décalages gauche et supérieur ainsi que la largeur et la hauteur effectives réellement utilisées lors du prétraitement sont conservés et réutilisés lors de la transformation inverse. Pour étendre jusqu'à une largeur et une hauteur fixes, utilisez respectivement les rapports de mise à l'échelle horizontale et verticale.

## Sélectionnez les échantillons dans lesquels des erreurs peuvent être observées

Utilisez une marque près du coin supérieur gauche et une marque près du bas pour la régression, et testez les écrans horizontaux et verticaux en même temps. Si la zone centrale semble correcte mais que l'erreur de bord augmente, vérifiez les unités de coordonnées, l'ordre de la largeur et de la hauteur, ainsi que le moment du recadrage jusqu'à la limite de l'image.

## Restaurer les deux coordonnées dans l'exemple

| Coordonnées d'entrée du modèle | Coordonnées de l'image originale | sens |
| --- | --- | --- |
| 320 × 320 | 640 × 360 | Centre de l'écran |
| 0 × 140 | 0 × 0 | Coin supérieur gauche de l'écran effectif |
| 0 × 0 | relève de la zone supplémentaire | ne peut pas être utilisé directement comme coin supérieur gauche de la cible |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Interface et contraintes de la bibliothèque Rockchip](https://github.com/airockchip/librga)

## Questions connexes

- [Recadrer du NV12 avec Rockchip RGA quand la boîte commence sur un pixel impair](/fr/articles/rockchip-rga-crop-roi-alignment/)
- [Un NPU Rockchip prédit toujours la même classe : vérifier les couleurs et le tenseur](/fr/articles/rockchip-rknn-rgb-bgr-probe/)
