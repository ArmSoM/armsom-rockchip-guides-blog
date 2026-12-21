---
title: 'RKNN détecte le jour mais échoue la nuit : revoir le jeu de calibration'
description: Laissez d'abord le modèle à virgule flottante et le modèle de quantification traiter le même lot d'images nocturnes.
excerpt: Laissez d'abord le modèle à virgule flottante et le modèle de quantification traiter le même lot d'images nocturnes. Si les deux sont manqués, les données d’entraînement, l’exposition ou les conditions optiques méritent davantage d’être prioritaires. Si l'erreur se produit principalement après la quantification, passez au jeu d'étalonnage. Cela évite les problèmes de masquage en ajustant le seuil à plusieurs reprises.
translation_key: rockchip-rknn-night-calibration
slug: rockchip-rknn-night-calibration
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

Si les deux sont manqués, les données d’entraînement, l’exposition ou les conditions optiques méritent davantage d’être prioritaires. Si l'erreur se produit principalement après la quantification, passez au jeu d'étalonnage. Cela évite les problèmes de masquage en ajustant le seuil à plusieurs reprises.

## Prélèvement d'échantillons selon répartition sur site

Regroupez la lumière de jour, le rétroéclairage, la lumière sous la lampe, la lumière d'appoint infrarouge et le flou de mouvement, et enregistrez la source et le prétraitement de chaque groupe. Une centaine d'images adjacentes dans une vidéo continue peuvent être presque identiques, et des échantillons de temps, de distances et d'arrière-plans différents doivent être ajoutés. L'étalonnage et l'évaluation finale restent des ensembles indépendants.

## Des pertes record groupe par groupe

Correction des seuils de détection et des règles d'étiquetage, liste des vrais positifs, des faux positifs et des détections manquées pour chaque groupe, et visualisation manuelle de plusieurs images présentant les changements les plus importants. Si la moyenne globale est similaire mais que le groupe nocturne est nettement pire, l'opérateur sensible à la quantification doit être calibré ou vérifié autour de ce groupe.

## Effectuer un changement limité

Tout d'abord, remplacez uniquement l'échantillon d'étalonnage, en conservant le même modèle, la taille d'entrée et l'application de l'extrémité de la carte. Le test a ensuite été retesté en utilisant les images nocturnes conservées, puis vérifié pour voir s'il y avait une augmentation des fausses alarmes au cours de la journée. Les conditions d'échantillonnage sont écrites dans la description du modèle à la livraison pour faciliter la réévaluation après le remplacement du capteur.

## Remplir le dossier du test de nuit

| Conditions | Preuve sauvegardée en premier | Observations clés |
| --- | --- | --- |
| Sous le réverbère | Le même cadre et annotation d'origine | Détection manquée de piétons avec rétroéclairage |
| Lumière de remplissage infrarouge | État du commutateur de lumière de remplissage | Cible surexposée à courte portée |
| Feux de voiture qui passent | Images continues et temps d'exposition | Si les fausses alarmes sont concentrées dans la zone en surbrillance |

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Questions connexes

- [Un NPU Rockchip prédit toujours la même classe : vérifier les couleurs et le tenseur](/fr/articles/rockchip-rknn-rgb-bgr-probe/)
- [Porter un modèle RKNN du RK3588 vers le RK3576 : conversion et vérification](/fr/articles/rockchip-npu-model-cross-target/)
