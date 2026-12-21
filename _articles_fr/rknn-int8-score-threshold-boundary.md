---
title: Pourquoi une détection RKNN disparaît au seuil INT8
description: Suivre un candidat depuis sa valeur entière jusqu’au test appliqué en post-traitement.
excerpt: Suivre un candidat depuis sa valeur entière jusqu’au test appliqué en post-traitement.
translation_key: rknn-int8-score-threshold-boundary
slug: rknn-int8-score-threshold-boundary
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- INT8
- post-processing
image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image_alt: Trois entiers adjacents du même tenseur donnent des scores autour du seuil
---

## Repérer le tenseur de scores

Fixer l’image, le modèle et la position du candidat. Relever l’indice de sortie, le type, la quantification, l’échelle et le point zéro. Coordonnées, classes et somme auxiliaire peuvent avoir des paramètres distincts. Utiliser directement les flottants si le runtime les fournit déjà.

## Calculer autour du seuil

Pour un score à quantification affine par tenseur, appliquer (q − zp) × scale. Avec une échelle de 0,02 et un point zéro de −5, les entiers 19, 20 et 21 donnent 0,48, 0,50 et 0,52. À 0,50, le sort du candidat central dépend de l’inclusion de l’égalité.

```text
scale = 0.02     zp = -5
q = 19     (19 + 5) × 0.02 = 0.48
q = 20     (20 + 5) × 0.02 = 0.50
q = 21     (21 + 5) × 0.02 = 0.52
```

![Trois entiers adjacents du même tenseur donnent des scores autour du seuil](/assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp)

## Suivre un seul candidat

Journaliser l’entier et sa valeur reconstruite, puis compter les boîtes après préfiltrage, choix de classe et NMS. Pour un logit, appliquer l’activation prévue avant de comparer à une probabilité. Vérifier le type signé, l’arrondi et l’opérateur avant de modifier le seuil global.

Conservez ces trois valeurs comme test de post-traitement. Avant la NMS, la comparaison des scores reconstruits conserve un candidat avec un seuil strict et deux avec un seuil inclusif. Un écart à ce stade oriente vers les préfiltres.

## Sources et lectures complémentaires

- [Rockchip · RKNN Model Zoo / YOLOv8 postprocess.cc](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/cpp/postprocess.cc)
- [RKNN2 SDK V2.5.0 · Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)
