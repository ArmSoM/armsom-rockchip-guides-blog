---
title: 'Porter un modèle RKNN du RK3588 vers le RK3576 : conversion et vérification'
description: Pour les plates-formes qui sont toutes deux prises en charge par les outils RKNN, les cibles de compilation et les contraintes d'exécution doivent toujours être vérifiées.
excerpt: Pour les plates-formes qui sont toutes deux prises en charge par les outils RKNN, les cibles de compilation et les contraintes d'exécution doivent toujours être vérifiées. Utilisez ONNX, des échantillons d'étalonnage et des scripts de conversion comme ressources sources pour enregistrer des résultats de conversion sans ambiguïté pour chaque cible. De cette manière, le modèle de détection transmis sur Sige7 peut être transplanté sur Sige5 de manière ordonnée.
translation_key: rockchip-npu-model-cross-target
slug: rockchip-npu-model-cross-target
lang: fr
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Utilisez ONNX, des échantillons d'étalonnage et des scripts de conversion comme ressources sources pour enregistrer des résultats de conversion sans ambiguïté pour chaque cible. De cette manière, le modèle de détection transmis sur Sige7 peut être transplanté sur Sige5 de manière ordonnée.

## Conserver le même point de départ pour la comparaison

Gelez d'abord la valeur de contrôle du modèle d'origine, la signification du tenseur d'entrée et un ensemble d'images couvrant les scènes normales et limites. Définissez explicitement la plate-forme cible dans les deux configurations de conversion et enregistrez les alarmes de l'opérateur ou liées à la précision. N'étiquetez pas la puce cible simplement en changeant le nom du fichier.

## Comparez quelle couche commence à changer

Comparez la sortie de trame d'origine, la sortie convertie et la sortie d'extrémité de carte en séquence. Si les données d'entrée ont changé en raison de l'ordre des couleurs ou de la stratégie de mise à l'échelle, saisissez-les d'abord de manière uniforme. Pour juger du classement, vous pouvez comparer les premiers et le niveau de confiance. L'évaluation de la détection dépend également de la position de la trame et du seuil de post-traitement.

## Autoriser le déploiement à détecter les incohérences

Enregistrez l'identification de la carte cible et le résumé du modèle dans la configuration de l'application, et enregistrez le fichier réellement sélectionné pendant la phase de chargement. Le rapport de régression répertorie le taux de précision, la distribution fastidieuse et les échantillons ayant échoué par type de carte afin d'éviter de traiter un seul exemple comme étant « encadré » comme un achèvement multiplateforme.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Questions connexes

- [Livrer un modèle RKNN avec le bon runtime Rockchip et la bonne image système](/fr/articles/rockchip-rknn-host-runtime-manifest/)
- [Un NPU Rockchip prédit toujours la même classe : vérifier les couleurs et le tenseur](/fr/articles/rockchip-rknn-rgb-bgr-probe/)
