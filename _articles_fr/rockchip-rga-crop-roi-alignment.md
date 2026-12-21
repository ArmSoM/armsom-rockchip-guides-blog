---
title: Recadrer du NV12 avec Rockchip RGA quand la boîte commence sur un pixel impair
description: Le cadre de détection est une coordonnée à virgule flottante et l'accélérateur d'image reçoit un rectangle avec des contraintes de format, de taille de pas et de limite.
excerpt: Le cadre de détection est une coordonnée à virgule flottante et l'accélérateur d'image reçoit un rectangle avec des contraintes de format, de taille de pas et de limite. Si la trame du modèle est transmise directement à RGA, une erreur peut être signalée lorsque la cible est proche du bord. La base de sondage commerciale et la base de sondage réelle doivent être conservées séparément pour faciliter l'explication des différences de position après le recadrage.
translation_key: rockchip-rga-crop-roi-alignment
slug: rockchip-rga-crop-roi-alignment
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Si la trame du modèle est transmise directement à RGA, une erreur peut être signalée lorsque la cible est proche du bord. La base de sondage commerciale et la base de sondage réelle doivent être conservées séparément pour faciliter l'explication des différences de position après le recadrage.

## Afficher les contraintes de l'échantillonnage de chrominance

La chrominance pour NV12 est partagée par 2 x 2 pixels de luminance horizontalement et verticalement. La légalité des points de départ et des tailles de recadrage dépend également de la génération et du format du RGA. Vérifiez le tableau de support actuel de la librga, utilisez son interface d'inspection pour vérifier les descriptions d'entrée et de sortie et ne généralisez pas les règles d'alignement d'une certaine puce à toutes les plates-formes.

## Traitement d'une boîte englobante

Supposons que la zone d'intervention commerciale commence à partir de x = 101 et que la combinaison actuelle nécessite un point de départ pair, qui peut être étendu vers la gauche jusqu'à 100 et que la limite droite est recalculée. S'il a atteint le bord de l'écran, il doit être recadré en un rectangle valide avant et après l'expansion. Transmettez le décalage de la base métier par rapport à la nouvelle base d'échantillonnage au post-traitement.

## Utiliser les coins pour faire de la régression

Sélectionnez au moins les rectangles supérieur gauche, inférieur droit et très étroits, et enregistrez les paramètres de soumission réels et les valeurs de retour. Les cibles centrées ordinaires passent toujours, mais il ne peut pas être prouvé que les coins et les cibles minuscules peuvent également être rognés correctement.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Interface et contraintes de la bibliothèque Rockchip](https://github.com/airockchip/librga)
- [Création d'un pipeline de caméras reproductible avec V4L2 et GStreamer](https://blog.armsom.org/fr/articles/005-v4l2-gstreamer-camera-pipeline/)

## Questions connexes

- [Corriger le décalage des boîtes YOLO sur Rockchip après un redimensionnement letterbox](/fr/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Bords corrompus en NV12 sur Rockchip : vérifier le pas de ligne et le décalage UV](/fr/articles/rockchip-nv12-row-stride-green-frame/)
