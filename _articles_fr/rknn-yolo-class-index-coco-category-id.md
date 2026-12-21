---
title: RKNN dessine la bonne boîte. Pourquoi COCO l’évalue-t-il dans la mauvaise classe ?
description: Suivez une détection depuis la sortie du modèle jusqu’au libellé affiché et à l’identifiant exporté.
excerpt: Suivez une détection depuis la sortie du modèle jusqu’au libellé affiché et à l’identifiant exporté.
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- YOLOv8
- COCO
image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image_alt: L’indice 11 désigne stop sign ; l’identifiant COCO saute 12 et vaut 13.
---

## Trois champs pour une boîte

Fixez l’image et le modèle sur la carte ArmSoM. Relevez l’indice de classe à partir de zéro, le libellé affiché et le category_id du JSON d’évaluation. Même avec les bonnes coordonnées et le bon score, un identifiant décalé fait chercher à l’évaluateur un objet d’une autre catégorie.

## Tester une rupture dans la numérotation

Dans l’exemple COCO de YOLOv8 du Rockchip Model Zoo, l’indice 0 désigne person et l’identifiant vaut 1. Essayez aussi l’indice 11. Il désigne stop sign et son identifiant est 13. Un simple décalage de +1 donnerait 12. Un test limité à person laisse passer l’erreur.

![L’indice 11 désigne stop sign ; l’identifiant COCO saute 12 et vaut 13.](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*L’indice 11 désigne stop sign ; l’identifiant COCO saute 12 et vaut 13.*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## Distribuer la table avec le modèle

Conservez l’ordre des classes d’entraînement et la table du jeu d’évaluation. Contrôlez le JSON produit pour deux classes voisines et une classe après une rupture. Si le libellé affiché est faux, vérifiez l’ordre des étiquettes. Si seule l’évaluation est fausse, commencez par l’exporteur.

Un jeu personnalisé à trois classes peut utiliser les ID 2, 7 et 19. Associez-les explicitement dans l’ordre d’entraînement. Si un indice dépasse le nombre de classes, vérifiez les versions du modèle et de la table avant de valider l’évaluation.

**L’image affiche « stop sign ». Pourquoi vérifier aussi le JSON ?**

Prenez une image avec un seul panneau stop. Pour le même cadre, relevez l’indice, le libellé affiché et l’identifiant exporté. Avec l’ordre COCO habituel des 80 classes, la suite « 11, stop sign, 11 » signale une erreur dans la table d’export. La dernière valeur doit être 13. Reprenez ensuite la même image.

## Sources et lectures complémentaires

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [Pourquoi une détection RKNN disparaît au seuil INT8](/fr/articles/rknn-int8-score-threshold-boundary/)
