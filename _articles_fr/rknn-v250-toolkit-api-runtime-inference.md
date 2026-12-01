---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Durée, enregistrement et inférence de l'opérateur
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-runtime-inference
slug: rknn-v250-toolkit-api-runtime-inference
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Durée, enregistrement de l'opérateur et inférence . Paramètres complets, exemples et contraintes de la plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Durée, enregistrement de l'opérateur et inférence . Paramètres complets, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-runtime-inference/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Portée et source de la plate-forme {#platform-scope-and-source}

Cet article suit le PDF du fournisseur RKNN V2.5.0. Seuls les puces et les interfaces listées dans la source sont en champ d'application. Pour une carte ArmSoM, vérifiez d'abord les versions SoC, NPU, Toolkit/Runtime, SDK/BSP et noyau. Aucune validation matérielle ArmSoM n'a été effectuée; les exemples de sources et les mesures ne sont pas des résultats de test ArmSoM.

## Navigation des séries {#series-navigation}

- [Exigences et cycle de vie de l'objet](/fr/articles/rknn-v250-toolkit-api-requirements-lifecycle/)
- [Paramètres de configuration et de quantification du modèle](/fr/articles/rknn-v250-toolkit-api-configuration/)
- [Plaçage de la Caffe, du TensorFlow, de l'ONNX et du PyTorch](/fr/articles/rknn-v250-toolkit-api-model-loading/)
- [Construction, quantification hybride et exportation](/fr/articles/rknn-v250-toolkit-api-build-quantize-export/)
- [Désorption, enregistrement et inférence de l'opérateur](/fr/articles/rknn-v250-toolkit-api-runtime-inference/)
- [Requêtes d'exactitude, de performance, de mémoire et de périphérique](/fr/articles/rknn-v250-toolkit-api-evaluation-query/)
- [Génération, construction et exécution d'exemples de déploiement C++](/fr/articles/rknn-v250-toolkit-api-cpp-codegen/)

{% raw %}

<!-- source EN p19 unit 97 -->

## 7 API d'initialisation et d'inférence des temps d'exécution {#7-runtime-initialization-and-inference-apis}

<!-- source EN p19 unit 98 -->

### 7.1 Chargement du modèle RKNN {#71-loading-rknn-model}

<!-- source EN p19 unit 99 -->

| API | load_rknn |
| --- | --- |
| Descriptif | Charger le modèle RKNN. Après le chargement du modèle RKNN, il n'est pas nécessaire d'effectuer les étapes de configuration du modèle, de chargement du modèle et de construction du modèle RKNN. Et le modèle chargé se limite à la connexion au matériel NPU pour l'acquisition de données d'inférence ou de performance. Il ne peut être utilisé pour l'analyse de simulateur ou de précision. |
| Paramètre | chemin : chemin du fichier modèle RKNN. |
| Valeur de retour | 0: Charger avec succès. |
| Valeur de retour | -1: La charge a échoué. |

<!-- source EN p19 unit 100 -->

Le code de l'échantillon est le suivant:

<!-- source EN p19 unit 101 -->

```python
# Load the mobilenet_v1 RKNN model in the current path
ret = rknn.load_rknn(path='./mobilenet_v1.rknn')
```

<!-- source EN p19 unit 102 -->

### 7.2 Initialiser l'environnement de temps de course {#72-initialize-runtime-environment}

<!-- source EN p19 unit 103 -->

Avant d'inférence ou d'évaluation des performances, l'environnement d'exécution doit être initialisé. Cette interface détermine le type d'exécution (plateforme matérielle ou simulateur de logiciel).

<!-- source EN p19 unit 104 -->

| API | init_runtime |
| --- | --- |
| Descriptif | Initialiser l'environnement d'exécution. |
| Paramètre | cible: la plate-forme matérielle cible prend maintenant en charge 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588'. La valeur par défaut est "Aucun", signifie que le modèle fonctionne sur simulateur. Remarque : Lorsque la cible est définie à None, l'interface build ou hybrid_quantization doit être appelée en premier. |
| Paramètre | device_id: Numéro d'identité du périphérique, si plusieurs périphériques sont connectés à un PC, ce paramètre doit être spécifié qui peut être obtenu en appelant l'interface "list_devices". La valeur par défaut est None. |
| Paramètre | perf_debug: option de mode débogue pour l'évaluation des performances. En mode débogage, le temps de fonctionnement de chaque couche peut être obtenu, sinon seul le temps de fonctionnement total du modèle peut être donné. La valeur par défaut est Faux. |
| Paramètre | eval_mem : Indique si vous entrez le mode d'évaluation de la mémoire. Si défini True, l'interface eval_memory peut être appelée plus tard pour récupérer l'utilisation de la mémoire du modèle en cours d'exécution. La valeur par défaut est Faux. |
| Paramètre | async_mode : Indique s'il faut utiliser le mode asynchrone. La valeur par défaut est Faux. Lorsque vous appelez l'interface d'inférence, il faut définir l'image d'entrée, exécuter le modèle et récupérer le résultat d'inférence. Si le mode asynchrone est activé, le réglage de l'entrée du cadre courant sera effectué simultanément avec l'inférence du cadre précédent, de sorte que, en plus du premier cadre, chaque cadre ultérieur peut masquer le temps d'entrée du paramètre, améliorant ainsi les performances. En mode asynchrone, le résultat d'inférence retourné à chaque fois est le cadre précédent. (Non supporté) |
| Paramètre | core_mask: Définit les cœurs NPU à l'exécution. La plate-forme prise en charge est RK3588 / RK3576, et les configurations prises en charge sont les suivantes : RKNN.NPU_CORE_AUTO : Indique le modèle de programmation automatique, qui fonctionne automatiquement sur le noyau NPU actuellement inactif. RKNN.NPU_CORE_0: Indique l'exécution du noyau NPU0. RKNN.NPU_CORE_1: Indique l'exécution du noyau NPU1. RKNN.NPU_CORE_2: Indique l'exécution du noyau NPU2. RKNN.NPU_CORE_0_1: Indique l'exécution simultanée des cœurs NPU0 et NPU1. RKNN.NPU_CORE_0_1_2: Indique les cœurs NPU0, NPU1, NPU2 en même temps. RKNN.NPU_CORE_ALL: Indique le nombre de cœurs NPU en fonction de la plate-forme. La valeur par défaut est "RKNN.NPU_CORE_AUTO". Note : RK3576 n'a que 2 cœurs, de sorte que NPU_CORE_2 et NPU_CORE_0_1_2 ne peuvent pas être configurés. |
| Paramètre | fallback_prior_device: définissez le périphérique précédent lorsque OP n'est pas supporté par NPU. actuellement pris en charge: 'gpu' ou 'cpu', 'gpu' est uniquement valable pour la plate-forme qui a du matériel gpu. La valeur par défaut est 'cpu'. |
| Valeur de retour | 0: Initialiser l'environnement d'exécution avec succès. |
| Valeur de retour | -1: Initialiser l'environnement d'exécution a échoué. |

<!-- source EN p20 unit 106 -->

Le code de l'échantillon est le suivant:

<!-- source EN p20 unit 107 -->

```python
# Initialize the runtime environment
ret = rknn.init_runtime(target='rk3566')
```

<!-- source EN p20 unit 108 -->

### 7.3 Enregistrez l'opérateur personnalisé {#73-register-custom-operator}

<!-- source EN p20 unit 109 -->

La fonction de cette interface est d'enregistrer un opérateur personnalisé.

<!-- source EN p20 unit 110 -->

| API | reg_custom_op |
| --- | --- |
| Descriptif | Enregistrez l'opérateur personnalisé, uniquement pris en charge pour le modèle ONNX. |
| Paramètre | custom_op: Classe opérateur personnalisée. Pour l'utilisateur doit personnaliser un nouveau OP, qui n'est pas dans la spécification OP ONNX. Le op_type de ce nouveau OP est recommandé pour commencer par «cst», et les fonctions «shape_infer» et «compute» doivent être mises en œuvre par l'utilisateur. Note : La classe opérateur custom_op est uniquement utilisée pour la conversion et la génération de modèles RKNN avec opérateurs personnalisés. Lors du déploiement sur le côté de l'appareil, vous devez également vous référer au chapitre 5.5 du « Guide utilisateur SDK RKNN ». |
| Valeur de retour | 0: Succès. |
| Valeur de retour | - C'est un échec. |

<!-- source EN p21 unit 111 -->

Le code de l'échantillon est le suivant:

<!-- source EN p21 unit 112 -->

```python
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
    op_type = 'cstSoftmax'
    def shape_infer(self, node, in_shapes, in_dtypes):
        out_shapes = in_shapes.copy()
        out_dtypes = in_dtypes.copy()
        return out_shapes, out_dtypes
    def compute(self, node, inputs):
        x = inputs[0]
        axis = get_node_attr(node, 'axis')
        x_max = np.max(x, axis=axis, keepdims=True)
        tmp = np.exp(x - x_max)
        s = np.sum(tmp, axis=axis, keepdims=True)
        outputs = [tmp / s]
        return outputs

ret = rknn.reg_custom_op(cstSoftmax)
```

<!-- source EN p21 unit 113 -->

### 7.4 Inférence avec le modèle RKNN {#74-inference-with-rknn-model}

<!-- source EN p21 unit 114 -->

Cette interface démarre l'inférence du modèle RKNN et obtient le résultat de l'inférence.

<!-- source EN p21 unit 115 -->

| API | inférence |
| --- | --- |
| Descriptif | Utilisez le modèle pour effectuer l'inférence avec l'entrée spécifiée et obtenir le résultat de l'inférence. Si la cible est définie sur le NPU Rockchip lors de l'initialisation de l'environnement d'exécution, l'inférence du modèle est effectuée sur la plate-forme matérielle spécifiée. Si la cible n'est pas définie, l'inférence du modèle est effectuée sur le simulateur. |
| Paramètre | entrées : Liste des entrées à déduire, Le type d'objet est ndarray. |
| Paramètre | data_format: La liste de mise en page des données d'entrée. "nchw" ou "nhwc" , valable uniquement pour les entrées de 4 dims. La valeur par défaut est None, signifie que toutes les entrées sont en page "nhwc". |
| Paramètre | inputs_pass_through: Le drapeau pass_through. La valeur par défaut est None, signifie que toutes les entrées ne sont pas transmises. En mode non-pass_through, l'outil réduira la moyenne, divisera la variance, etc. avant que l'entrée soit passée au pilote NPU; en mode pass_through, ces opérations ne seront pas effectuées. La valeur de ce paramètre est une liste. Par exemple, pour passer input0 et non input1, la valeur de ce paramètre est [1, 0]. |
| Valeur de retour | résultats : Le résultat de l'inférence, le type d'objet est la liste ndarray. |

<!-- source EN p21 unit 116 -->

Le code de l'échantillon est le suivant:

<!-- source EN p21 unit 117 -->

Pour le modèle de classification, comme mobilenet_v1, le code est le suivant (voir exemple/tfilte/mobilenet_v1 pour le code complet):

<!-- source EN p21 unit 118 -->

```python
# Preform inference for a picture with a model and get a top-5 result
outputs = rknn.inference(inputs=[img])
show_outputs(outputs)
```

<!-- source EN p22 unit 119 -->

Le résultat du top 5 est le suivant :

<!-- source EN p22 unit 120 -->

```text
-----TOP 5-----
[ 156] score:0.928223 class:"Shih-Tzu"
[ 155] score:0.063171 class:"Pekinese, Pekingese, Peke"
[ 205] score:0.004299 class:"Lhasa, Lhasa apso"
[ 284] score:0.003096 class:"Persian cat"
[ 285] score:0.000171 class:"Siamese cat, Siamese"
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
