---
title: 'Exportation de RKNN3 MoE : valider les experts routés avant le modèle complet'
description: Le Ministère de l'environnement sépare les experts utilisés pour un calcul des paramètres totaux stockés.
excerpt: Le Ministère de l'environnement sépare les experts utilisés pour un calcul des paramètres totaux stockés.
translation_key: rknn3-v120-moe-export
slug: rknn3-v120-moe-export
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
image: /assets/rknn3-v120/rknn3-v120-moe-export-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-moe-export-en.webp
social_image_alt: 'Exportation de modèle MoE : Inspecter la structure experte → Vérifier la mise en page du poids → Valider un calque → Valider le modèle et l''appareil'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Le Ministère de l'environnement sépare les experts utilisés pour un calcul des paramètres totaux stockés. Le déploiement des bords nécessite donc plus qu'un nombre de paramètres actifs : poids, routage, caches et ressources de modèle complet toute la matière.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Exportation de modèle MoE : Inspecter la structure experte → Vérifier la mise en page du poids → Valider un calque → Valider le modèle et l'appareil](/assets/rknn3-v120/rknn3-v120-moe-export-en.webp)](/assets/rknn3-v120/rknn3-v120-moe-export-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Identifier la frontière d'exportation {#identify-the-export-boundary}

Le guide d'adaptation V1.2.0 représente des experts routés à travers `rknn::exUnifiedMoE`; l'expert partagé et la combinaison restent en dehors de ce nœud. Sa contrainte de lot actuelle est 1, et les poids matriciaux utilisent `[in,out]`.

Confirmer le schéma de poids initial avant de décider de la transposer. Appliquer une transposition deux fois peut corrompre une représentation correcte tout en laissant des dimensions apparemment plausibles.

## Structure séparée des données numériques {#separate-structure-from-numerical-evidence}

| Révision | Preuves |
| --- | --- |
| Structure | Experts, routage, entrées/sorties et point de combinaison |
| Poids | Mise en page, emballage, dtype et somme de contrôle |
| Comportement numérique | Sorties de référence et erreur sur des entrées identiques |
| Modèle complet | Sorties d'application et mesures de qualité |

La revue structurelle ne permet pas de détecter chaque erreur numérique. Un test numérique ne peut pas exercer toutes les branches. Les deux formes de preuve sont nécessaires.

## Utiliser un résultat de calque pour expliquer une défaillance du modèle {#use-a-layer-result-to-explain-a-model-failure}

Enregistrer une entrée de calque fixe est souvent plus utile que de ne garder que la réponse finale générée. Décidez si la référence contient uniquement des experts routés ou le module complet, puis comparez les sorties équivalentes.

Inspecter l'erreur maximale et son emplacement en même temps que l'erreur moyenne. Si quelques jetons divergent fortement, élargir la couverture des entrées au lieu de laisser une moyenne masquer les échecs locaux. Changer la disposition, le routage ou la quantification un à la fois.

## Traiter explicitement les options non soutenues {#treat-unsupported-options-explicitly}

La section 3.2 indique que `enable_moe_tc` n'est pas implémenté/non pris en charge, bien qu'elle soit par la suite décrite comme étant activée. Cet article le traite comme indisponible et conserve le paramètre désactivé par défaut pour l'évaluation initiale.

Un nom de paramètre dans la documentation n'est pas une preuve d'une fonctionnalité livrable. Préserver ensemble les résultats de la version, du statut des capacités et de la vérification.

## Continuer vers l'acceptation du produit {#continue-toward-product-acceptance}

Après validation de la couche, mesurer la mémoire modèle complet, démarrage, inférence soutenue et récupération. Établir les résultats selon la taille des entrées plutôt que d'utiliser une courte prompte comme preuve pour chaque contexte. Aucune conversion ou mesure du MoE n'a été effectuée ici, et aucune revendication de capacité de modèle ou de vitesse de génération n'est faite pour les produits ArmSoM.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/08_RKNN3_MoE_ONNX_Export_And_Conversion_Guide_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/08_RKNN3_moe%E7%BB%93%E6%9E%84%E5%AF%BC%E5%87%BA%E9%80%82%E9%85%8D%E8%AF%B4%E6%98%8E_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent : [L'opérateur RKNN3 vérifie : pourquoi un nom supporté n'est pas suffisant](/fr/articles/rknn3-v120-operator-audit/)
- Suivant : [RKNN3 MCP : rendre le travail de déploiement revisible et récupérable](/fr/articles/rknn3-v010-mcp-deployment/)
