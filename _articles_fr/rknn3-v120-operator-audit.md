---
title: 'L''opérateur RKNN3 vérifie : pourquoi un nom pris en charge n''est pas suffisant'
description: Une erreur de conversion courante est l'hypothèse qu'un opérateur énuméré dans un manuel doit fonctionner dans chaque modèle.
excerpt: Une erreur de conversion courante est l'hypothèse qu'un opérateur énuméré dans un manuel doit fonctionner dans chaque modèle.
translation_key: rknn3-v120-operator-audit
slug: rknn3-v120-operator-audit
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
image: /assets/rknn3-v120/rknn3-v120-operator-audit-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-operator-audit-en.webp
social_image_alt: 'Contraintes de l''opérateur: Inventaire des nœuds graphiques → Sélectionnez la section cible → Vérifiez les types et les formes → Construisez un cas minimal'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Une erreur de conversion courante est l'hypothèse qu'un opérateur énuméré dans un manuel doit fonctionner dans chaque modèle. Le déploiement dépend également du matériel cible, du type de données, des formes, des combinaisons d'attributs et des valeurs connues lors de la compilation.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Contraintes de l'opérateur: Inventaire des nœuds graphiques → Sélectionnez la section cible → Vérifiez les types et les formes → Construisez un cas minimal](/assets/rknn3-v120/rknn3-v120-operator-audit-en.webp)](/assets/rknn3-v120/rknn3-v120-operator-audit-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Ouvrir la bonne section de plate-forme {#open-the-correct-platform-section}

La référence V1.2.0 sépare RK182X et RK3572. Les entrées décrivent les types, les dimensions et les restrictions de paramètres, avec des étiquettes de mise en œuvre telles que Subgraph, Regemit, NRV, NRVReg et Runtime/Simulateur. Un chemin documenté n'implique pas une exécution identique sur chaque cible.

Enregistrez l'entrée exacte et la version SDK, pas seulement une capture d'écran d'une liste de noms supportés.

## Les nœuds graphiques d'inventaire d'abord {#inventory-graph-nodes-first}

Cet exemple éditorial ONNX lit la structure sans charger les données de poids externes. Il ne décide pas de la compatibilité RKNN3 :

```python
from collections import Counter
import onnx

model = onnx.load("model.onnx", load_external_data=False)
counts = Counter((node.domain or "ai.onnx", node.op_type)
                 for node in model.graph.node)
for (domain, op_type), count in sorted(counts.items()):
    print(domain, op_type, count)
```

Il faut ONNX. Utilisez la sortie comme point de départ pour l'examen, et non comme certificat de support automatique.

## Examiner les cas individuels de nœuds {#review-individual-node-instances}

| Vérifier | Question |
| --- | --- |
| Tapez | Quels sont les types d'entrée, de poids et de sortie? |
| Forme | Les dimensions, les gammes de lots et les gammes dynamiques sont-elles définies? |
| Attributs | Cette combinaison est-elle limitée? |
| Constantes | Les valeurs requises sont-elles disponibles lors de la compilation? |
| Voisins | Les contraintes de transposition, de diffusion ou de fusion changent-elles? |

Deux nœuds avec le même nom d'opérateur peuvent avoir des formes différentes. L'inspection du premier événement peut manquer le cas en cause.

## Réduire à un problème reproductible {#reduce-to-a-reproducible-problem}

Gardez les entrées et les relations nécessaires autour du noeud défaillant, puis vérifiez si un graphique plus petit reproduit la défaillance. Si la simplification l'enlève, documentez ce qui a changé et rétabli les conditions progressivement.

Pour un modèle privé, les problèmes structurels peuvent être isolés avec des données synthétiques de dimensions correspondantes. Les problèmes d'exactitude nécessitent en fin de compte des intrants réels ou des produits de référence fiables.

## Revalider les réécritures du modèle {#revalidate-model-rewrites}

Le remplacement d'un opérateur nécessite une comparaison comportementale ainsi qu'une autre conversion. Une compilation réussie peut encore introduire des copies, du travail CPU ou des changements numériques. Revérifier l'exactitude, le temps de bout en bout et la mémoire ensemble. Aucune compilation RKNN3 n'a été réalisée ici; le script stock ne remplace pas la référence de contraintes officielles.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/07_RKNN3_Supported_Operators_and_Constraints_Reference_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/07_RKNN3_%E7%AE%97%E5%AD%90%E6%94%AF%E6%8C%81%E4%B8%8E%E7%BA%A6%E6%9D%9F%E5%8F%82%E8%80%83_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent : [RKLLM3 Server : un chemin échelonné de l'inférence locale aux API d'application](/fr/articles/rknn3-v120-rkllm-server/)
- Suivant: [Exportation de RKNN3 MoE: valider les experts routés avant le modèle complet](/fr/articles/rknn3-v120-moe-export/)
