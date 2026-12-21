---
title: "Déployer RKNN3 sur RK3572 : conserver ensemble les fichiers .rknn et .weight"
description: "À partir de YOLOv6, distinguer une erreur de copie, un problème de compatibilité du moteur d’exécution et un écart de prétraitement."
excerpt: "À partir de YOLOv6, distinguer une erreur de copie, un problème de compatibilité du moteur d’exécution et un écart de prétraitement."
translation_key: "rknn3-model-weight-handoff"
slug: "rknn3-model-weight-handoff"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "ai"
products: []
tags: ["RKNN3", "RK3572", "YOLOv6", "déploiement"]
image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image_alt: "Modèle RKNN3, poids et image de référence dans un manifeste commun"
---

La démo YOLOv6 fonctionne sur le banc. Un collègue copie le fichier `.rknn` sur un second RK3572 et l’application échoue avant la première image. L’exemple RKNN3 de Rockchip attend aussi un fichier `.weight` issu de la même conversion. Des fichiers portant le bon nom peuvent appartenir à deux compilations différentes. [Exemple YOLOv6 de Rockchip](https://github.com/airockchip/rknn3-model-zoo/blob/main/examples/yolov6/README.md)

![Modèle RKNN3, poids et image de référence dans un manifeste commun](/assets/guides-20261208/rknn3-model-manifest.webp)

## Calculer les empreintes là où le résultat de référence a été obtenu

Lancez la première commande dans le répertoire du modèle qui a produit le résultat attendu. Livrez le fichier d’empreintes avec le modèle. Sur la cible, exécutez la seconde commande depuis le même répertoire relatif.

```bash
sha256sum yolov6n.rknn yolov6n.weight bus.jpg > SHA256SUMS
# Sur la machine de destination
sha256sum -c SHA256SUMS
```

Consignez la cible de conversion, les versions du Toolkit et du Runtime, le modèle source, la taille d’entrée, l’ordre des couleurs, la normalisation et la version du jeu d’étalonnage. L’empreinte valide l’intégrité du transfert. Un exemple d’entrée de référence permet ensuite de vérifier le comportement de l’application.

## Identifier la première étape qui échoue

| Symptôme | Premiers éléments à vérifier |
| --- | --- |
| Impossible d’ouvrir le modèle | Répertoire courant, chemins, tailles, droits de lecture et présence des poids associés |
| Les fichiers s’ouvrent, l’initialisation échoue | Cible de conversion, combinaison Runtime/pilote prise en charge et version de l’application |
| L’inférence aboutit mais les rectangles sont décalés | Échelle, marges, ordre RGB/BGR, seuils, classes et version du post-traitement |
| La première image passe puis une autre échoue | Entrée concernée, propriétaire des tampons, synchronisation et ordre de libération |

## Livrer une image de référence

Conservez une image partageable, son empreinte, la classe attendue, les coordonnées approximatives du rectangle et la tolérance numérique. Traitez-la avec la démo d’origine puis avec votre application. Si seuls les rectangles de votre application bougent, relevez l’échelle et les marges avant de relancer une quantification. Lors du passage à votre propre réseau, gardez le modèle, ses poids et les données d’essai sous un même identifiant de version. [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit) · [Guide ArmSoM de prise en main du NPU](/fr/articles/rockchip-npu-rknn2-rknn3-getting-started/)
