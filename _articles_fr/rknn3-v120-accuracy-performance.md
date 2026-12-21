---
title: 'Validation des modèles RKNN3 : précision, latence et mémoire dans un seul plan d''acceptation'
description: La conversion réussie prouve que des artefacts ont été produits.
excerpt: La conversion réussie prouve que des artefacts ont été produits.
translation_key: rknn3-v120-accuracy-performance
slug: rknn3-v120-accuracy-performance
lang: fr
date: '2026-11-14'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- Sige5
- CM5
tags:
- RKNN3
- RK182X
- RK3572
- Rockchip
- ArmSoM
- V1.2.0
image: /assets/rknn3-v120/rknn3-v120-accuracy-performance-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-accuracy-performance-en.webp
social_image_alt: 'Précision et performance: Modèle original de base → Comparer la sortie convertie → Valider sur la cible → Accepter les charges de travail réelles'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

La conversion réussie prouve que des artefacts ont été produits. Il n'établit pas de réponses correctes, de latence acceptable ou d'opérations stables à long terme. Définir les critères d'acceptation avant d'optimiser, sinon un essai plus rapide peut masquer la perte de précision ou l'utilisation croissante de la mémoire.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Précision et performance: Modèle original de base → Comparer la sortie convertie → Valider sur la cible → Accepter les charges de travail réelles](/assets/rknn3-v120/rknn3-v120-accuracy-performance-en.webp)](/assets/rknn3-v120/rknn3-v120-accuracy-performance-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Préserver une référence digne de confiance {#preserve-a-trustworthy-reference}

Le guide de développement couvre la conversion, la quantification, l'évaluation et le déploiement, aux côtés de KV Cache, LoRA et PagedAttention. Pour une base de référence technique, geler le modèle original et le prétraitement, puis comparer les artefacts convertis sur le même ensemble d'essais.

Pour la vision, conservez à la fois l'image source et le tenseur prétraité. Pour la langue, conservez le texte, les modèles, la configuration du tokenizer et les conditions de génération. Un nom de fichier seul peut masquer les changements dans l'ordre des couleurs, le redimensionnement ou l'incitation.

## Donnez à chaque objectif son propre seuil {#give-each-objective-its-own-threshold}

| Dimension | Preuves utiles | Preuves insuffisantes |
| --- | --- | --- |
| Précision | Distribution métrique et de défaillance de l'application | Une capture d'écran attrayante |
| Latence | Latence initiale, à l'état d'équilibre et à la queue | Seulement le plus rapide |
| Mémoire | Comportement maximal et à répétition | Une lecture après le démarrage |

Les seuils proviennent de la demande. Les systèmes interactifs priorisent le temps d'attente; les pipelines de détection doivent aussi tenir compte des événements manqués et du travail en attente. Une mesure ne peut représenter toutes les exigences du produit.

## Changer une variable majeure à la fois {#change-one-major-variable-at-a-time}

Comparer le modèle original, une conversion non quantifiée, une conversion quantifiée et un appareil se traduit par étapes. Lorsque la précision change, d'abord prouver que les entrées correspondent, puis identifier la plus ancienne divergence significative.

La formulation différente d'un modèle générique n'est pas automatiquement une défaillance. Préparer des questions factuelles, des exigences de format de sortie, des instructions longues et des entrées non valides, avec une méthode de notation explicite. Inclure les cas échoués plutôt que de ne sélectionner que des réponses impressionnantes.

## Mesurer la demande complète {#measure-the-complete-request}

Enregistrement, prétraitement, queue, inférence et posttraitement séparément. L'amélioration de l'inférence seule peut ne pas résoudre les réponses lentes des utilisateurs. Les étapes d'un pipeline asynchrone peuvent se chevaucher; les mesures effectuées à partir de différentes fenêtres ne peuvent pas être simplement ajoutées.

Modèle de résultat-enregistrement éditorial :

```text
case_id,model_sha256,input_sha256,run_mode,
load_ms,queue_ms,inference_ms,end_to_end_ms,
peak_memory_mb,quality_score,error
```

Remplissez-le avec les résultats mesurés, pas les scores prévus.

## Régression après optimisation {#regress-after-optimization}

Conservez un ensemble de régression fixe et ajoutez des échantillons de champ. Revérifier l'exactitude, le nettoyage et la récupération des ressources après avoir modifié la quantification, la politique de cache ou la concordance. Les capacités de documentation et les exemples ne sont pas des mesures de produit ArmSoM. Aucun point de repère matériel n'a été effectué pour cet article.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/02_RKNN3_SDK_Development_Guide_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/02_RKNN3_SDK_%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent : [RKNN3 premier déploiement : de la vérification environnementale à l'inférence reproductible](/fr/articles/rknn3-v120-first-deployment/)
- Suivant : [RKNN3 Toolkit Python : rendre les scripts de conversion de modèle traçables](/fr/articles/rknn3-v120-toolkit-python-workflow/)
