---
title: 'Un NPU Rockchip prédit toujours la même classe : vérifier les couleurs et le tenseur'
description: Traiter le BGR lu par OpenCV comme RVB et interpréter la mémoire NHWC comme NCHW peut produire des tenseurs avec une taille correcte mais une signification erronée.
excerpt: Traiter le BGR lu par OpenCV comme RVB et interpréter la mémoire NHWC comme NCHW peut produire des tenseurs avec une taille correcte mais une signification erronée. Le modèle fonctionne donc avec succès mais donne à plusieurs reprises des classifications étranges. En vérifiant d'abord le prétraitement avec des données pouvant être calculées manuellement, il est plus facile d'en trouver la cause qu'en observant de vraies photos.
translation_key: rockchip-rknn-rgb-bgr-probe
slug: rockchip-rknn-rgb-bgr-probe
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

Le modèle fonctionne donc avec succès mais donne à plusieurs reprises des classifications étranges. En vérifiant d'abord le prétraitement avec des données pouvant être calculées manuellement, il est plus facile d'en trouver la cause qu'en observant de vraies photos.

## Construire une entrée asymétrique

Faites une image test avec du rouge à gauche et du bleu à droite, et ajoutez un petit bloc vert dans un coin. Enregistrez les octets ou les statistiques réels avant d'alimenter le modèle. Si l'ordre des canaux dans la zone rouge est incorrect, vérifiez d'abord la conversion des couleurs. Si les couleurs sont mal alignées à plusieurs reprises sur toute la ligne, vérifiez à nouveau l’ordre des dimensions et la taille des pas.

## La normalisation de la vérification n'est effectuée qu'une seule fois

Répertoriez la plage initiale de pixels, les emplacements de soustraction et de mise à l'échelle, et indiquez si un traitement équivalent a été configuré lors de la conversion de la chaîne d'outils. L’exécution répétée du même processus sur les frontaux de l’application et du modèle entraînera des exceptions de portée. Comparez la valeur spécifique d'un pixel rouge à chaque étape sans exécuter au préalable l'ensemble des données.

## Retour à la vraie tâche

La mire de test est utilisée pour vérifier le canal de données et n'est pas responsable de l'évaluation de la précision du modèle. Après correction, utilisez un petit échantillon étiqueté pour comparer les résultats finaux du cadre et de la plaque d'origine, et enregistrez cette carte de sonde dans la régression de l'application pour éviter que des erreurs de couleur ne soient réintroduites lorsque la bibliothèque de lecture est remplacée.

## La valeur de référence d'un morceau de sonde rouge

| étape | Exemple de pixel unique dans la zone rouge |
| --- | --- |
| RVB 8 bits | Rouge 255 Vert 0 Bleu 0 |
| BGR 8 bits | Bleu 0 Vert 0 Rouge 255 |
| RVB divisé seulement par 255 | Rouge 1,0 Vert 0 Bleu 0 |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Questions connexes

- [Corriger le décalage des boîtes YOLO sur Rockchip après un redimensionnement letterbox](/fr/articles/rockchip-yolo-letterbox-coordinate-map/)
- [RKNN détecte le jour mais échoue la nuit : revoir le jeu de calibration](/fr/articles/rockchip-rknn-night-calibration/)
