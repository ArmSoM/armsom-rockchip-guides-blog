---
title: 'RKNN3 Toolkit Python : rendre les scripts de conversion des modèles traçables'
description: Un script de conversion est à la fois un outil de développement et un enregistrement de livraison.
excerpt: Un script de conversion est à la fois un outil de développement et un enregistrement de livraison.
translation_key: rknn3-v120-toolkit-python-workflow
slug: rknn3-v120-toolkit-python-workflow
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
image: /assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp
social_image_alt: 'Conversion du modèle Python : Geler le modèle et la configuration → Vérifiez chaque valeur de retour → Exporter des artefacts assortis → Stocker les journaux et les hashes'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Un script de conversion est à la fois un outil de développement et un enregistrement de livraison. Un projet maintenu doit identifier les entrées, la configuration et le logiciel utilisés, ainsi que l'étape exacte qui a échoué.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Conversion du modèle Python : Geler le modèle et la configuration → Vérifiez chaque valeur de retour → Exporter des artefacts assortis → Stocker les journaux et les hashes](/assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp)](/assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Ne pas déduire les importations du nom SDK {#do-not-infer-imports-from-the-sdk-name}

La V1.2.0 importe sa classe avec `from rknn.api import RKNN`. Le chemin de conversion utilise `config`, `load_onnx`, `build`, `export_rknn` et `release`. Les fichiers `.rknn` exportés et les fichiers `.weight` qui les accompagnent doivent être gérés comme des artefacts d'une compilation.

Des espaces de noms similaires à Python rendent un environnement incorrect facile à ignorer. Confirmer l'emplacement réel de l'importation avant de déboger la configuration du modèle.

## Identifier l'environnement utilisé par le script {#identify-the-environment-used-by-the-script}

Ce diagnostic éditorial est en lecture seule et ne convertit pas un modèle:

```python
import sys
from importlib.util import find_spec

print("python:", sys.executable)
spec = find_spec("rknn")
print("rknn:", None if spec is None else spec.origin)
```

Enregistrer sa sortie avec l'enregistrement d'installation. Trouver un module ne prouve pas que la bonne version a été installée ou qu'un modèle s'exécutera.

## Donner à chaque étape un résultat vérifiable {#give-each-stage-a-verifiable-result}

| Étape | Enregistrer |
| --- | --- |
| Entrée | Modèle de somme de contrôle, poids externes et définitions des entrées |
| Configuration | Choix de cibles, de prétraitement et de quantification |
| Construire | État, journal et durée du retour |
| Exportations | Correspondance des fichiers, tailles et montants de contrôle |
| Validation | Inputs fixes, sorties et comparaison de référence |

Une étape ratée doit arrêter la livraison. Un ancien fichier laissé dans un répertoire de sortie n'est pas une preuve que la construction actuelle a réussi. Séparer les répertoires par un identifiant de construction et promouvoir les artefacts seulement après validation.

## Traiter le nettoyage comme faisant partie de la conception de l'interface {#treat-cleanup-as-part-of-interface-design}

Assignez la propriété des objets et des fichiers temporaires. Les voies de défaillance devraient libérer les ressources acquises tout en préservant les journaux de diagnostic. Ne pas avaler les exceptions ou traiter l'existence d'un fichier de sortie comme un critère de succès.

## Fournir un paquet d'intégration {#deliver-an-integration-package}

Un transfert d'intégration ArmSoM devrait inclure la configuration du modèle, les exigences environnementales et les échantillons d'essai fixes. Enregistrer la conversion de l'achèvement séparément de l'acceptation sur une révision matérielle ArmSoM particulière. Aucune conversion SDK n'a été exécutée pour cet article ; consultez la référence versionnée pour les paramètres complets, les défauts et les restrictions.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/03_RKNN3_Toolkit_Python_API_Reference_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/03_RKNN3_Toolkit_Python_API_%E5%8F%82%E8%80%83_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent: [Validation des modèles RKNN3: précision, latence et mémoire dans un plan d'acceptation](/fr/articles/rknn3-v120-accuracy-performance/)
- Suivant : [RKNN3 Toolkit Lite : Inférence de Python et propriété asynchrone des ressources](/fr/articles/rknn3-v120-lite-python-inference/)
