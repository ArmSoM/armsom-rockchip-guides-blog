---
title: Livrer un modèle RKNN avec le bon runtime Rockchip et la bonne image système
description: Le fichier modèle est nommé « dernière version » et peut difficilement être utilisé pour localiser des défauts sur site.
excerpt: Le fichier modèle est nommé « dernière version » et peut difficilement être utilisé pour localiser des défauts sur site. Une livraison RKNN fiable doit être en mesure de déterminer vers quel SoC le modèle a été converti, quel ensemble d'outils a été utilisé pour le générer et sur quelle image cible il a été vérifié. Il est plus efficace de fournir ces faits avec le modèle que de stocker un script de transformation distinct.
translation_key: rockchip-rknn-host-runtime-manifest
slug: rockchip-rknn-host-runtime-manifest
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

Une livraison RKNN fiable doit être en mesure de déterminer vers quel SoC le modèle a été converti, quel ensemble d'outils a été utilisé pour le générer et sur quelle image cible il a été vérifié. Il est plus efficace de fournir ces faits avec le modèle que de stocker un script de transformation distinct.

## Laisser une identité pour chaque produit

Enregistrez les valeurs de contrôle, la version de l'outil de conversion, la plate-forme cible, la taille d'entrée, la configuration de quantification et l'échantillon d'entrée du modèle d'origine et du fichier RKNN. L'extrémité de la carte enregistre ensuite le temps d'exécution réellement chargé, les informations sur le pilote, l'image système et la version de l'application. Les bibliothèques installées sur la machine de développement ne représentent pas celles chargées par le processus cible.

## Mettre une image d'acceptation reconnaissable

Sélectionnez une image dont l'emplacement, la catégorie et la quantité sont faciles à vérifier manuellement, et enregistrez la tolérance entre les résultats du prétraitement d'entrée et la sortie attendue. Après le déploiement, exécutez d'abord le programme de référence officiel, puis exécutez le programme métier. Lorsque le premier réussit et que le second échoue, la portée peut être réduite au traitement des entrées, à la liaison ou au post-traitement.

## Comment revenir en arrière lorsqu'un problème survient

Conservez la dernière description passée du modèle, du programme et de l'environnement d'exploitation en groupes. Si une anomalie se produit après le remplacement du modèle, utilisez d'abord le diagramme d'acceptation d'origine pour revérifier, puis effectuez une restauration à variable unique. Cet enregistrement peut également aider les deux équipes à confirmer si le « même modèle » est bien le même document.

## Ce qu'il faut sauvegarder d'affilée lors du déploiement et de la remise

| objet | Questions auxquelles il faut répondre |
| --- | --- |
| Modèle | Quel est le SoC cible et le résumé du fichier ? |
| Conversion | Quelle version de l'outil a traité quel ensemble d'entrées |
| Fin de planche | Quelle bibliothèque est réellement chargée par l'application ? |
| Acceptation | A quelle sortie et tolérance correspond l'entrée fixe ? |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Questions connexes

- [Porter un modèle RKNN du RK3588 vers le RK3576 : conversion et vérification](/fr/articles/rockchip-npu-model-cross-target/)
- [Assurer la traçabilité des images Radxa et ArmSoM par source, empreinte et révision](/fr/articles/radxa-download-image-provenance/)
