---
title: 'Porter une application de vision de l’Orange Pi Zero 3 vers RKNN : que réutiliser ?'
description: Orange Pi Zero 3 utilise Allwinner H618.
excerpt: Orange Pi Zero 3 utilise Allwinner H618. La lecture de caméra, le rapport de messages et l'affichage de pages Web déjà en cours d'exécution peuvent être utilisés comme actifs de migration, et le lien RKNN pour Rockchip NPU doit être placé sur du matériel prenant en charge la chaîne d'outils. Voyons d’abord quelle étape de la procédure existante est la plus longue.
translation_key: orange-pi-zero3-h618-rknn-decision
slug: orange-pi-zero3-h618-rknn-decision
lang: fr
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

La lecture de caméra, le rapport de messages et l'affichage de pages Web déjà en cours d'exécution peuvent être utilisés comme actifs de migration, et le lien RKNN pour Rockchip NPU doit être placé sur du matériel prenant en charge la chaîne d'outils. Voyons d’abord quelle étape de la procédure existante est la plus longue.

## Faire du raisonnement une fonction indépendante

Enregistrez une image d'entrée, la taille attendue du modèle, la table des catégories et la signification des champs de sortie. Utilisez la même interface pour appeler d'abord l'implémentation CPU d'origine, puis connectez-vous au modèle converti sur Sige5. La couche métier lit uniquement les résultats et peut vérifier indépendamment la logique de notification ou d’enregistrement.

## Laissez deux implémentations voir la même entrée

Prenez des images du fichier d'enregistrement et corrigez les méthodes de couleur, de recadrage et de mise à l'échelle. Comparez d'abord l'emplacement cible, le classement des catégories et les changements de confiance, puis introduisez la caméra en temps réel. Si la différence dans les résultats ne se produit qu’avec une entrée en temps réel, l’accent doit être mis sur la caméra et le timing du prétraitement.

## Évaluer la consommation électrique et le retard de l'ensemble de la machine

Sélectionnez la durée d'exécution réelle, la fréquence d'images et les conditions d'alimentation électrique, et mesurez la consommation d'énergie moyenne et le délai de réponse pour la même tâche. Des instantanés légèrement planifiés peuvent suffire, mais une inférence multicanal continue peut valoir la peine de changer de matériel. Le jugement doit revenir à la fréquence des tâches sur site.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration officielle au niveau de la carte Orange Pi Zero 3](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepizero3.conf)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Questions connexes

- [Quand une caméra sur Raspberry Pi Zero 2 W a-t-elle besoin d’un NPU ?](/fr/articles/pi-zero-camera-event-budget/)
- [Porter un modèle RKNN du RK3588 vers le RK3576 : conversion et vérification](/fr/articles/rockchip-npu-model-cross-target/)
