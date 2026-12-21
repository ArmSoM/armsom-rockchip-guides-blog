---
title: RKNN2 SDK V2.5.0 · FAQ, gestion des erreurs et références
description: RKNN2 SDK V2.5.0 · FAQ, gestion des erreurs et références · Série complète de guides de développement
excerpt: FAQ, gestion des erreurs et références
translation_key: rknn-v250-sdk-guide-faq
slug: rknn-v250-sdk-guide-faq
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme : cet article suit le guide de développement de Rockchip RKNN2 SDK V2.5.0, incluant seulement les combinaisons SoCs, Linux/Android Runtime et Toolkit indiquées par la source. Les fonctionnalités s'appliquent dans les conditions de puce, SDK, pilote et noyau dans chaque section, pas automatiquement à chaque carte ArmSoM. Vérifiez les versions BSP, NPU, Runtime et modèle avant le déploiement. Aucune validation matérielle ArmSoM n'a été effectuée; les journaux, les figures de performance et les exemples appartiennent à la source.

Sources et correction: le chinois suit le chinois V2.5.0 (182 pages); l'anglais, le russe et l'allemand suivent le français V2.5.0 (208 pages). Les informations techniques propres à une source sont conservées; le contenu de la version antérieure n'est pas présenté comme un fait nouveau. Les chiffres chinois proviennent du PDF chinois; les chiffres EN/RU/DE proviennent du PDF anglais, y compris les diagrammes de flux vectoriels extraits séparément. Les numéros de section et d'équation originaux demeurent. Certaines références croisées de sources utilisent encore des numéros de chapitres anciens; les exemples de capacité en forme dynamique contiennent -1224+140=264, TP_NORM les états de support conflit, et des noms tels que init()/rknn.val_perf() diffèrent des descriptions ultérieures de l'API. Ces problèmes de source sont conservés et doivent être vérifiés par rapport aux en-têtes/références API réels de V2.5.0 SDK avant l'exécution. Le code et les paramètres restent; les emballages PDF et les continuations de table sont réparés.

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN2 SDK V2.5.0 · 22/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

[9. Déploiement avec l’API C et génération de code](/fr/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Déploiement Python avec Toolkit Lite2](/fr/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. API Matmul et dispositions des matrices](/fr/articles/rknn-v250-sdk-guide-matmul/)

[12. Configuration multicœur du NPU et performances](/fr/articles/rknn-v250-sdk-guide-multicore/)

[13. Modèles à formes dynamiques et déploiement](/fr/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

**FAQ, gestion des erreurs et références**

{% raw %}

## 5.4 FAQ et gestion des erreurs {#54-faqs-and-error-handling}

### 5.4.1 Problème d'environnement SDK NPU {#541-npu-sdk-environment-problem}

Compatibilité de la version

pilote du noyau NPU et Runtime

Il est recommandé de mettre à niveau le pilote du noyau NPU vers la version 0.9.2 ou ultérieure. Lors de la rencontre de problèmes, mettre à jour la dernière version du pilote du noyau NPU en premier.

La relation de compatibilité entre les modèles exportés par RKNN-Toolkit2 et la version Runtime est présentée dans le tableau ci-dessous.

Tableau 5-6 Correspondance entre le modèle RKNN et la version Runtime

| Version modèle RKNN | Version d'exécution |
| --- | --- |
| 1.2.0 | &gt;=1.2.0 et &lt;=1.5.0 |
| 1.3.0 | &gt;=1,3 et &lt;=1,0 |
| 1.4.0 | &gt;=1,4.0 et &lt;=1,0.5.0 |
| 1.5.0 | 1.5.0 |
| 1.5.2 | &gt;=1.5.2 |
| 1.6.0 | &gt;=1.5.2 |
| 2.0.0 | &gt;=2.0.0 |
| 2.1.0 | &gt;=2.0.0 |

Comment mettre à jour le pilote du noyau NPU

Il est recommandé de mettre à jour le firmware complet pour mettre à jour le pilote NPU. Le firmware correspondant peut être fourni par le vendeur.

Utilisation de NPU dans l'environnement Docker sur le tableau

Lorsque vous déployez des applications avec Docker sur le tableau, si vous voulez utiliser des ressources NPU, vous devez cartographier les ressources liées au NPU lors du démarrage du conteneur. La commande de référence est la suivante :

```text
docker run -t -i --privileged -v /dev/dri/renderD129:/dev/dri/renderD129 -v /proc/device-
tree/compatible:/proc/device-tree/compatible -v /usr/lib/librknnrt.so:/usr/lib/librknnrt.so ai_application:v1.0.0
/bin/bash
```

Attention aux paramètres suivants : - /dev/dri/renderD129 : Noeud de périphérique NPU RK3588. Runtime s'appuie sur ce nœud pour activer le NPU. - /proc/device-tree/compatible: Ce fichier enregistre le modèle SOC. Des composants tels que RKNN-Toolkit Lite2 se basent sur ce fichier pour obtenir les informations actuelles de SOC. - /usr/lib/librknnrt.so : L'emplacement où la bibliothèque Runtime est stockée. RKNN-Toolkit Lite2 et l'API RKNPU2 C comptent sur ce fichier pour utiliser les ressources NPU. - ai_application:v1.0.0 : Le nom de l'image et la version utilisée par le conteneur à démarrer.

### 5.4.2 Problème d'installation de la trousse d'outils RKNN2 {#542-rknn-toolkit2-installation-issue}

Les contraintes de dépendance de RKNN-Toolkit2 sont trop strictes, ce qui provoque une défaillance de l'installation

Lorsque toutes les bibliothèques dépendantes ont été installées mais que les versions de certaines bibliothèques ne correspondent pas aux exigences, vous pouvez essayer d'ajouter le paramètre "no-deps" après la commande d'installation pour sauter la vérification d'environnement lors de l'installation de la bibliothèque Python. Par exemple:

```text
pip install rknn-toolkit2*.whl --no-deps
```

Notes de dépendance PyTorch

La fonction de chargement du modèle PyTorch de RKNN-Toolkit2 dépend de PyTorch. Les modèles PyTorch sont divisés en modèles à point flottant et en modèles quantifiés (y compris les modèles quantifiés QAT et PTQ).

Pour les modèles exportés par PyTorch 1.6.0, il est recommandé de déclasser la version PyTorch dont RKNN-Toolkit2 dépend à 1.6.0 pour éviter les pannes de chargement.

Pour les modèles quantifiés (QAT, PTQ), nous recommandons d'utiliser PyTorch 1.10~1.13.1 pour exporter le modèle, et de mettre à niveau la version PyTorch dont dépend RKNN-Toolkit2 à 1.10~1.13.1.

En outre, lors du chargement d'un modèle PyTorch, il est recommandé que la version PyTorch utilisée pour exporter le modèle original soit aussi cohérente que possible avec la version PyTorch sur laquelle dépend RKNN-Toolkit2.

Les versions recommandées sont 1.6.0, 1.9.0, 1.10 et 1.13.1.

Notes de dépendance TensorFlow

La fonction de chargement du modèle TensorFlow de RKNN-Toolkit2 dépend de TensorFlow. Comme la compatibilité entre les versions TensorFlow est généralement faible, d'autres versions peuvent causer des erreurs de chargement du modèle RKNN-Toolkit2. Par conséquent, lors du chargement d'un modèle TensorFlow, il est recommandé que la version TensorFlow utilisée pour exporter le modèle original soit conforme à la version TensorFlow sur laquelle dépend RKNN-Toolkit2.

Les problèmes causés par la version TensorFlow sont généralement reflétés dans l'étape "rknn.load_tensorflow()" et le message d'erreur indique le chemin TensorFlow dépendant.

Les versions TensorFlow recommandées sont 2.6.2 ou 2.8.0.

Règles de nommage du paquet d'installation RKNN-Toolkit2 Prise en charge des artefacts de version

1.5.2 À titre d'exemple, les règles de nommage des roues du paquet RKNN-Toolkit2 sont les suivantes:

```text
rknn_toolkit2-1.5.2+b642f30c-cp38-cp38-linux_x86_64.whl
```

rknn_toolkit2 : nom de l'outil.

1.5.2: numéro de version.

b642f30c: commit id.

cp&lt;xx&gt;-cp&lt;xx&gt; : la version Python applicable, par exemple, cp38-cp38 signifie que la version Python applicable est 3.8.

linux_x86_64: type de système et architecture CPU.

Veuillez installer le paquet correspondant selon votre système d'exploitation, l'architecture CPU et la version Python, sinon l'installation échouera.

Existe-t-il une version Linux de RKNN-Toolkit2

RKNN-Toolkit2 n'a pas de version Linux ARM. Si vous avez besoin d'utiliser l'interface Python pour l'inférence sur ARM Linux, vous pouvez installer RKNN-Toolkit-lite2, qui peut exécuter l'inférence avec Python sur ARM Linux.

La bibliothèque de dépendance bfloat16 ne parvient pas à installer

Une erreur survient lors de l'installation de la bibliothèque de dépendance bfloat16, comme suit :

![Figure 5-19 bfloat16 carnet de défaillance d'installation de bibliothèque dépendant](/assets/images/rknn-v250/sdk-guide/en/p185-figure-01.webp)

Figure 5-19 bfloat16 carnet de défaillance d'installation de bibliothèque dépendant

Changez la source pip vers la source Alibaba, ou mettez à jour RKNN-Toolkit2 en version
1.5.0 ou plus tard (versions 1.5.0 et plus tard ont supprimé la dépendance à
bfloat16 bibliothèque).

### 5.4.3 Description des paramètres de conversion du modèle {#543-model-conversion-parameters-description}

Cette section traite principalement de l'utilisation des paramètres couramment utilisés au stade de la conversion du modèle.

Paramètres déterminés par le modèle

Lors de la conversion du modèle, les interfaces rknn.config() et rknn.build() affectent le résultat de la conversion du modèle.

Les nœuds d'entrée et de sortie spécifiés par rknn.load_onnx() et rknn.load_tensorflow() affectent le résultat de conversion du modèle.

Les tailles d'entrée spécifiées par rknn.load_pytorch() et rknn.load_tensorflow() affectent le résultat de conversion du modèle.

Vous pouvez vous référer aux étapes de base suivantes pour la conversion du modèle:

1. Préparer les données de quantification et fournir le fichier dataset.txt.

2. Déterminez la plate-forme NPU à utiliser par le modèle, comme RK3566, RV1106, etc., et remplissez le paramètre target_platform dans l'interface rknn.config().

3. Lorsque l'entrée est une image à 3 canaux et que les données de quantification sont en format image (comme jpg, png), vous devez confirmer si l'entrée du modèle est RGB ou BGR pour déterminer la valeur du paramètre quant_img_RGB2BGR dans l'interface rknn.config().

4. Confirmer les paramètres de normalisation utilisés lors de l'entraînement du modèle pour déterminer les valeurs des paramètres mean_values et std_values dans l'interface rknn.config.

5. Confirmez la taille d'entrée du modèle et remplissez-le dans les paramètres correspondants de l'interface de charge, comme le paramètre input_size_list dans l'interface rknn.load_pytorch().

6. Confirmer le nombre de bits de quantification du modèle pour déterminer la valeur du paramètre quantized_dtype dans l'interface rknn.config(). Cette étape peut être ignorée lorsque le modèle n'est pas quantifié ou qu'un modèle déjà quantifié est chargé.

7. Confirmer l'algorithme de quantification à utiliser pour la quantification du modèle pour déterminer la valeur du paramètre quantized_algorithm dans l'interface rknn.config(). Cette étape peut être ignorée lorsque le modèle n'est pas quantifié ou qu'un modèle déjà quantifié est chargé.

8. Confirmer si le modèle doit être quantifié pour déterminer la valeur du paramètre do_quantization dans l'interface rknn.build(). Lors du choix de quantifier le modèle, le paramètre dataset dans l'interface rknn.build() doit également être rempli pour spécifier les données d'étalonnage de quantification.

**9. Compatibilité entre les plates-formes des modèles RKNN**

Pour le paramètre de plate-forme défini par target_platform de rknn.config(), la relation de compatibilité est la suivante:

Les modèles utilisés sur les plateformes RK3566 et RK3568 sont compatibles.

Les modèles utilisés sur les plateformes RK3588 et RK3588S sont compatibles.

Les modèles utilisés sur les plateformes RV1103 et RV1106 sont compatibles.

**10. Format et exigences des données d ' étalonnage de la quantification**

Il existe deux options pour le format des données d'étalonnage de quantification. L'un est le format d'image (jpg, png), que RKNN-Toolkit2 lit à travers les interfaces OpenCV; l'autre est le format npy, que RKNN-Toolkit2 lit à travers les interfaces numpy.

Pour les modèles avec une entrée d'image non RGB/BGR, il est recommandé de fournir les données de quantification au format npy de numpy.

**11. Comment remplir le fichier dataset.txt pour les modèles multi-entrées**

La quantification du modèle nécessite le fichier dataset.txt pour spécifier les chemins des données de quantification. La règle est qu'une ligne sert d'un ensemble d'entrées; lorsque le modèle a plusieurs entrées, les entrées multiples sont écrites sur la même ligne et séparées par des espaces.

Par exemple, pour un modèle à simple entrée utilisant deux ensembles de données de quantification :

```text
sampleA.npy
sampleB.npy
```

Pour un modèle à trois entrées, deux séries de données de quantification sont remplies comme suit:

```text
sampleA_in0.npy sampleA_in1.npy sampleA_in2.npy
sampleB_in0.npy sampleB_in1.npy sampleB_in2.npy
```

**12. Confirmer le paramètre quant_img_RGB2BGR de rknn.config()**

Lorsque vous utilisez des images (jpg, png) comme données de quantification, vous devez envisager de définir le paramètre quant_img_RGB2BGR.

Si le modèle est formé avec des images RGB, définissez le paramètre quant_img_RGB2BGR à False ou laissez-le déréglé. Et lors de l'inférence avec l'interface d'inférence Python ou l'API RKNPU2 C, entrez des images RGB.

Si le modèle est formé avec des images BGR, définissez le paramètre quant_img_RGB2BGR à True. Mais lors de l'inférence avec l'interface d'inférence Python ou l'API RKNPU2 C, vous devez aussi saisir des images BGR (quant_img_RGB2BGR n'affecte que les images lues à partir du jeu de calibration de quantification).

Si les données de quantification sont en format npy de numpy, il est recommandé de ne pas utiliser le paramètre quant_img_RGB2BGR pour éviter toute confusion dans l'utilisation.

**13. Ordre de calcul de la moyenne, std et quant_img_RGB2BGR dans rknn.config()**

Comme quant_img_RGB2BGR ne contrôle que la conversion des canaux lors de la lecture des images de calibrage pendant la quantification et n'affecte pas d'autres étapes, l'interface d'inférence RKNN-Toolkit2 et l'API RKNPU2 C n'effectuent que la soustraction moyenne d'abord et ensuite la division de déviation standard (std) sur les données d'entrée, sans aucune opération de conversion des canaux.

**14. Réglage mean_values et std_values dans rknn.config() lorsque le modèle a une entrée non-3-canal ou plusieurs entrées**

Les formats de réglage de mean_values et std_values sont les mêmes. Prenez mean_values comme exemple.

Si l'entrée a des canaux N, la valeur de mean_values est [[channel_1, channel_2, channel_3, channel_4, ..., channel_n]].

Lorsqu'il y a plusieurs entrées, la valeur de mean_values est [[channel_1, channel_2, channel_3, channel_4, ..., channel_n], [channel_1, channel_2, channel_3, channel_4, ..., channel_n]].

**15. Sélection de l'algorithme de correction des paramètres de quantification et du nombre d'images de quantification**

L'algorithme de quantification de RKNN-Toolkit2 (quantized_algorithm de rknn.config()) fournit trois algorithmes pour la correction des paramètres, à savoir normal, mmse et kl_divergence, avec normal utilisé par défaut. normal est l'algorithme de correction des paramètres de quantification conventionnel; mmse iterate sur les résultats de calcul des couches intermédiaires et clipse les valeurs de poids dans une certaine plage pour obtenir une précision d'inférence plus élevée. L'utilisation de mmse n'améliore pas nécessairement la précision de la quantification, mais par rapport à la méthode normale, la quantisation occupe plus de mémoire et prend plus de temps de conversion du modèle; l'algorithme de quantification kl_divergence prend un peu plus de temps que la normale, mais beaucoup moins de mmse, et peut obtenir une bonne amélioration dans certains scénarios (lorsque la distribution des fonctionnalités est inégale).

Il est recommandé d'utiliser l'algorithme normal en premier; si le résultat de quantification n'est pas bon, essayez l'algorithme mmse ou kl_divergence.

Lors de l'utilisation de l'algorithme normal ou kl_divergence, 20-200 ensembles de données sont recommandés pour la quantification. Lors de l'utilisation de mmse, 20-50 ensembles de données sont recommandés.

**16. Différences entre les entrées et les sorties de l ' inférence entre les modèles quantifiés et non quantifiés**

Lorsque vous appelez l'API générale RKNPU2 C (appelant l'API C sans utiliser pass_through ou zero_copy), le type de données d'entrée (comme les données uint8 et les données flottantes) n'a rien à voir avec la quantification du modèle. Le type de données des données de sortie peut être automatiquement traité en format flot32, ou vous pouvez choisir de produire directement le résultat de l'inférence du modèle, auquel cas le type de données est le même que celui du noeud de sortie. L'utilisation de l'interface d'inférence Python est légèrement différente. La relation spécifique est la suivante :

Tableau 5-7 Différences entre l'interface d'inférence Python et l'interface générale de l'API C

| Après la quantification du modèle | Inférence de python (rknn.inference()) | C Inférence de l'API (rknn.run()) (non pass_through, zero_copy) |
| --- | --- | --- |
| Indique si le type d'entrée est limité | Pas de restrictions. L'entrée de rknn.inference() est un tableau numpy qui porte un attribut de type de données lui-même, et l'entrée est automatiquement convertie dans le format de données requis par le modèle RKNN. | Pas de restrictions. Le paramètre rknn_tensor_type de rknn_inputs peut être réglé sur RKNN_TENSOR_FLOAT32, RKNN_TENSOR_FLOAT16, RKNN_TENSOR_INT8, RKNN_TENSOR_UIN8, RKNN_TENSOR_INT16 selon l'entrée réelle. Une fois réglé, l'entrée est automatiquement convertie dans le format de données requis par le modèle RKNN. |
| Indique si le type de sortie change | Pas de changement. Peu importe si le modèle est quantifié, l'interface rknn.inference() de Python retourne toujours la sortie de flotteur. Aucun autre type de données ne peut être sélectionné. | Change. Avec les sorties rknn attr de l'API C RKNPU2, want_float=1 peut être configuré pour obtenir une sortie flottante. Après quantification, want_float=0 peut être défini, auquel cas les données brutes de sortie du dernier noeud sont des données de sortie, par exemple des données int8 lorsque quantifiées en i8. |
| Indique si le format d'entrée change (NCHW, NHWC) | Pas de changement. Peu importe si le modèle est quantifié, le paramètre data_format de l'interface rknn.inference() peut être réglé à nchw ou nhwc au besoin. | Pas de changement. Peu importe si le modèle est quantifié, le paramètre rknn_tensor_format de la structure d'entrées rknn peut être réglé sur NCHW ou NHWC au besoin. |

Existe-t-il un mode de précompilation en ligne

RKNN-Toolkit2 ne prend en charge que l'exportation de modèles précompilés hors ligne, et ne supporte pas l'exportation de modèles précompilés en ligne (qui est supporté par RKNN-Toolkit1), donc il n'y a pas le choix entre les modes précompilés hors ligne et précompilés en ligne.

Le modèle RKNN converti par RKNN-Toolkit peut-il être utilisé sur la plate-forme RK3566

Non.

Le modèle RKNN converti par RKNN-Toolkit est applicable aux plateformes telles que RK1806 / RK1808 / RK3399Pro / RV1109 / RV1126; la plate-forme RK3566 nécessite le modèle RKNN converti par RKNN-Toolkit2. Le modèle RKNN converti par RKNN-Toolkit2 est applicable aux plateformes telles que RK3566 / RK3568 / RK3588 / RK3588S / RV1103 / RV1106 / RK3562 / RK3576 / RV1126B.

Pour obtenir des instructions sur l'utilisation de l'outil RKNN-Toolkit, veuillez consulter le projet suivant :

https://github.com/airockchip/rknn-toolkit

Pour obtenir des instructions sur l'utilisation de l'outil RKNN-Toolkit2, veuillez consulter le projet suivant :

https://github.com/airockchip/rknn-toolkit2

### 5.4.4 Cadre d'apprentissage approfondi FAQ {#544-deep-learning-framework-faqs}

#### 5.4.4.1 DE PROFESSIONNELLE ET DE CORRESPONDANCE DES CADRES D'APPRENTISSAGE APPUYÉS PAR RKNN-TOOLKIT2 {#5441-deep-learning-frameworks-and-corresponding-versions-supported-by-rknn-toolkit2}

Veuillez vous référer au chapitre 2.1.

#### 5.4.4.2 LISTE OP DE SOUTIEN POUR CHAQUE CADRE {#5442-op-support-list-for-each-framework}

RKNN-Toolkit2 a différents niveaux de support pour différents cadres. Pour plus d'informations, veuillez consulter le document RKNNToolkit2_OP_Support dans le lien suivant:

https://github.com/airockchip/rknn-toolkit2/blob/master/doc/

#### 5.4.4.3 FAQ À propos de la CONVERSION MODÈLE ONNX {#5443-faqs-about-onnx-model-conversion}

"Message d'analyse d'erreur" apparaît lors du chargement du modèle

Par exemple, la conversion du modèle examples/onnx/resnet50v2 échoue et l'invite est la suivante:

```text
E load_onnx: Catch exception when loading onnx model: /rknn_resnet_demo/resnet50v2.onnx!

E lod_onnx: Traceback (most recent call last):

E load_onnx: File "rknn/api/rknn_base.py", line 1094, in rknn.api.rknn_base.RKNNBase.load_onnx

E load_onnx: File "/usr/local/lib/python3.6/dist-packages/onnx/__init__.py", line 115, in load_model

……

E load_onnx: google.protobuf.message.DecoderError: Error parsing message
```

La raison peut être que le modèle resnet50v2.onnx est endommagé (si le modèle entier n'est pas téléchargé). Re-téléchargez le modèle et assurez-vous que sa valeur MD5 est correcte, comme:

```text
22ed6e6a8fb9192f0980acca0c941414 resnet50v2.onnx
```

La forme dynamique des entrées est-elle supportée?

Par exemple, la dimension d'entrée de ONNX est [-1, 3, -1, -1], ce qui signifie que les dimensions du lot, de la hauteur et de la largeur ne sont pas fixées. RKNN-Toolkit2 avant la version 1.5.2 ne supporte pas la forme dynamique de l'entrée.

Les versions 1.5.2 et suivantes prennent en charge les formes dynamiques d'entrée à travers le paramètre dynamic_input de rknn.config(), voir le chapitre 4.1.3 pour plus de détails.

Une erreur survient lors de la personnalisation du noeud de sortie

Par exemple, en appelant rknn.load_onnx() avec le paramètre de réglage des sorties et l'erreur se produit comme suit.

```text
E load_onnx: the '378' in outputs=['378', '439', '500'] is invalied!
```

Le log invite à ce que le noeud de sortie 378 soit invalide. Cela signifie que le paramètre de sortie doit être réglé sur le nom correct du noeud de sortie.

#### 54,4.4 FAQ au sujet de la conVERsion du modèle de pylône {#5444-faqs-about-pytorch-model-conversion}

Une erreur se produit lors du chargement d'un modèle Pytorch : torch._C n'a pas l'attribut _jit_pass_inline

Le journal des erreurs est le suivant:

```text
'torch._C' has no attribute '_jit_pass_inline'
```

Veuillez mettre à niveau PyTorch vers la version 1.6.0 ou ultérieure.

Format d'enregistrement des modèles Pytorch

Actuellement, seuls les modèles exportés par torch.jit.trace() sont pris en charge. L'interface torch.save() ne sauve que le dictionnaire de paramètres de poids, qui manque d'informations sur la structure du réseau et ne peut normalement être importée et convertie en modèle RKNN.

PytorchStreamReader a échoué pendant la conversion

Le journal des erreurs est le suivant:

```text
E Catch exception when loading pytorch model: ./mobilenet0.25_Final.pth!

E Traceback (most recent call last):

……

E cpp_module = torch._C.import_ir_module(cu, f, map_location, extra_files)

E RuntimeError: [enforce fail at inline container.cc:137]. PytorchStreamReader failed reading zip archive: faild
finding central directory frame #0 ……
```

La raison en est que le modèle PyTorch ne possède pas d'information sur la structure du réseau.

Habituellement, le fichier .pth ne contient que des poids mais pas des informations de structure de réseau. Pour exporter un modèle avec la structure réseau, initialisez la structure réseau correspondante et utilisez net.load_state_dict() pour charger le fichier .pth poids. Ensuite, utilisez l'interface torch.jit.trace() pour solidifier la structure et le poids du réseau. Enfin, utilisez torch.jit.save() pour enregistrer le modèle tracé au format .pt, qui peut être utilisé pour l'interface rknn.load_pytorch() pour le convertir en modèle RKNN.

KeyError rencontré pendant la conversion

Le journal des erreurs est le suivant:

```text
E Traceback (most recent call last):

……

E KeyError: 'aten::softmax'
```

Lorsqu'un message d'erreur sous la forme de KeyError: ‘aten::xxx=" apparaît, cela signifie que la version actuelle de l'opérateur ne la supporte pas. RKNN-Toolkit2 corrigera ces bogues à chaque mise à jour. Veuillez utiliser la dernière version de RKNN-Toolkit2 pour le résoudre.

"Erreur syntaxique en entrée! Erreur LexToken(xxx)" rencontrée lors de la conversion

Le journal des erreurs est le suivant:

```text
WARNING: Token 'COMMENT' defined, but not used

WARNING: There is 1 unused token

!!!!! Illegal character '"'

Syntax error in input! LexToken(NAMED_IDENTIFIER, 'fc', 1, 27)

!!!!! Illegal character '"'
```

Cette erreur est due à de nombreuses raisons. Dépannage dans l'ordre suivant :

1)Le torch.nn.module n'est pas hérité pour créer le réseau. Veuillez hériter du type de classe torch.nn.module pour créer le réseau, puis utiliser torch.jit.trace() pour générer le fichier pt.

2)Pour mettre à jour la version RKNN-Toolkit2 1.4.0 ou ultérieure, torch recommande les versions 1.6.0, 1.9.0, 1.10.0 ou 1.13.1.

#### 5.4.4.5 FAQ sur la CONVERSION DIXSORFLOW {#5445-faqs-about-tensorflow-model-conversion}

Erreur de modèle Tensorflow1.x

Chargement du modèle tensorflow1.x avec l'interface rknn.load_tensorflow(), un message d'erreur apparaît :

```text
E load_tensorflow: Catch exception when loading tensorflow model: ./yolov3_mobilenetv2.pb!

E load_tensorflow: Traceback (most recent call last):

……

E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects to be colocated with unknown node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'

E load_tensorflow: During handling of the above exception, another exception occurred:

E load_tensorflow: Traceback (most recent call last):

E load_tensorflow: File "rknn/api/rknn_base.py", line 990, in rknn.api.rknn_base.RKNNBase.load_tensorflow

……

E load_tensorflow: return func(*args, **kwargs)

E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
431, in import_graph_def

E load_tensorflow: raise ValueError(str(e))

E load_tensorflow: ValueError: Node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects
to be colocated with unknown node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'
```

Suggestion :

Si TensorFlow 1.x est actuellement installé, veuillez mettre à jour TensorFlow 2.x.

Mettre à jour RKNN-Toolkit2/RKNPU2 vers la dernière version.

Erreur de transformationGraph

Le journal des erreurs est le suivant:

```text
Traceback (most recent call last):

File "test.py", line 80, in <module>

input_size_list=[[1, 368, 368, 3]])

File "/usr/local/lib/python3.6/site-packages/rknn/api/rknn.py", line 68, in
load_tensorflow

input_size_list=input_size_list, outputs=outputs)

File "rknn/api/rknn_base.py", line 940, in
rknn.api.rknn_base.RKNNBase.load_tensorflow

File "/usr/local/lib/python3.6/dist-
packages/tensorflow/tools/graph_transforms/__init__", line 51, in
TransformGraph.transforms_string, status)

File "/usr/local/lib/python3.6/dist-
packages/tensorflow/python/framework/errors_impl.py". ;ome 548, in __exit__

C_api.TF_GetCode(self.status.status)

Tensorflow.python.framework.error_impl.InvalidArgumentError: Beta input to batch
norm has bad shape: [24]
```

Motif:

1)RKNN-Toolkit2 appelle la fonction native de TransformGraph de TensorFlow pour l'optimisation du modèle, mais elle échoue.

2)Une des raisons probables est que la version TensorFlow utilisée pour exporter le modèle n'est plus compatible avec la version actuellement installée.

Suggestion :

Utilisez la version 1.14.0 de TensorFlow pour exporter le modèle ou trouvez le même type de modèle dans d'autres cadres d'apprentissage approfondi.

"La forme doit être rang 4 mais est rang 0" erreur

Lors du chargement du modèle pb avec la commande comme suit:

```text
  rknn.load_tensorflow(tf_pb='./model.pb',

  inputs=["X","Y"],

  outputs=['generator/xs'],

  input_size_list=1, INPUT_SIZE, INPUT_SIZE, 3)
```

L'erreur se produit :

```text
  E load_tensorflow: Catch exception when loading tensorflow model: ./model.pb!

  E load_tensorflow: Traceback (most recent call last):

  E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
427, in import_graph_def

  E load_tensorflow: graph._c_graph, serialized, options) # pylint: disable=protected-access

  E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Shape must be rank 4 but is
rank 0 for 'generator/conv2d_3/Conv2D' (op: 'Conv2D') with input shapes: [], [7,7,3,32].
```

La raison peut être que le modèle est un modèle multi-entrées et que le input_size_list de rknn.load_tensorflow() n'est pas rempli selon les spécifications. Veuillez consulter l'utilisation suivante dans les exemples/fonctions/multi_input_test :

```text
  rknn.load_tensorflow(tf_pb='./conv_128.pb',

  inputs=['input1', 'input2', 'input3', 'input4'],

  outputs=['output'],

  input_size_list=[[1, 128, 128, 3], [1, 128, 128, 3],

  [1, 128, 128, 3], [1, 128, 128, 1]])
```

Dépannage lors du chargement des erreurs du modèle

D'abord, confirmez si le cadre d'apprentissage profond original peut charger le modèle et l'invoquer correctement.

Deuxièmement, veuillez mettre à jour la version RKNN-Toolkit2 vers la dernière version. Si le modèle a des couches (ou des OP) que RKNN-Toolkit2 ne supporte pas, le journal de débogage devrait l'inviter. Si nécessaire, appelez RKNN(verbose=True) pour activer plus de journaux de conversion.

Si elle ne peut toujours pas être résolue, veuillez fournir la version RKNN-Toolkit2 et le journal d'erreur détaillé à l'équipe de développement du NPU Rockchip.

### 5.4.5 Questions relatives au modèle de quantification {#545-model-quantification-issues}

Effet de quantification sur la taille du modèle

Il y a deux situations. Lorsque le modèle importé est un modèle quantisé, do_quantization=False de l'interface rknn.build() utilisera les paramètres de quantification dans le modèle. Lorsque le modèle importé est un modèle à point flottant, do_quantization=False n'effectuera pas de quantification, mais convertira les poids de flotteur32 en flotteur16, sans perte de précision. Les deux cas réduisent la taille du modèle, ce qui réduit l'espace disponible pour le modèle entier.

Lors de la quantification du modèle, l'image doit-elle être conforme à la taille de l'entrée du modèle?

Inutile.

RKNN-Toolkit2 redimensionnera automatiquement ces images. Cependant, l'opération de redimensionnement peut également modifier les informations d'image et avoir un certain impact sur la précision de quantification, il est donc préférable d'utiliser des images correspondant à la taille d'entrée.

Si les données de correction sont en format non image, comme le format npy, elles doivent être compatibles avec la forme saisie par le modèle.

Indique si les données de correction de quantification doivent être modifiées en fonction du paramètre rknn_batch_size

Inutile.

Le paramètre rknn_batch_size de rknn.build() ne modifiera que la dimension de lot du modèle RKNN finalement exporté (de 1 à rknn_batch_size), et n'affectera pas le processus de quantification. Par conséquent, les données de correction de la quantification devraient être préparées comme un modèle non-batch.

Pendant que le modèle de quantification, le programme de conversion est bloqué ou tué après une période de temps

Pendant le processus de quantification du modèle, RKNN-Toolkit2 attribuera la mémoire système partitionnée, ce qui peut provoquer la mort ou le blocage du programme.

Solution : Augmenter la mémoire de l'ordinateur ou augmenter la mémoire virtuelle ( partition d'épilation).

### 5.4.6 Questions relatives à la conversion des modèles {#546-model-conversion-issues}

Erreurs courantes de bug de conversion

Si vous rencontrez une erreur de conversion similaire à celle qui suit, elle est probablement causée par un bug dans la version actuelle. Vous pouvez essayer de mettre à jour RKNN-Toolkit2 à la dernière version.

Erreur similaire infer_shapes

```text
  (op_type:Mul, name:Where_2466_mul): Inferred elem type differs from existing elem type: (FLOAT) vs
(INT64)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1555, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 5409, in rknn.api.graph_optimizer.GraphOptimizer.run

  E build: File "rknn/api/graph_optimizer.py", line 5123, in
rknn.api.graph_optimizer.GraphOptimizer._fuse_ops

  E build: File "rknn/api/ir_graph.py", line 180, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 140, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 56, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/home/anaconda3/envs/rk2/lib/python3.6/site-packages/onnx/shape_inference.py", line 35, in
infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)

  E build: RuntimeError: Inferred elem type differs from existing elem type: (FLOAT) vs (INT64)
```

ou:

```text
E build: Traceback (most recent call last):
E build: File "rknn/api/rknn_base.py", line 1643, in
rknn.api.rknn_base.RKNNBase.build
E build: File "rknn/api/graph_optimizer.py", line 6256, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops
E build: File "rknn/api/ir_graph.py", line 285, in
rknn.api.ir_graph.IRGraph.rebuild
E build: File "rknn/api/ir_graph.py", line 149, in
rknn.api.ir_graph.IRGraph._clean_model
E build: File "rknn/api/ir_graph.py", line 62, in
rknn.api.ir_graph.IRGraph.infer_shapes
E build: File "/usr/local/lib/python3.6/dist-packages/onnx/shape_inference.py",
line 35, in infer_shapes
E build: inferred_model_str = C.infer_shapes(model_str, check_type)
E build: RuntimeError: Inferred shape and existing shape differ in rank: (0) vs
(3)
```

ou:

```text
  (op_type:ReduceMax, name:ReduceMax_18): Interred shape and existing shape differ in rank: (3) vs (0)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  ……

  E build: RuntimeError: Interred shape and existing shape differ in rank: (3) vs (0)
```

- Erreur _p_fuse_two_mul similaire

```text
  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6197, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/graph_optimizer.py", line 204, in rknn.api.graph_optimizer._p_fuse_two_mul

  E build: ValueError: non-broadcastable output operand with shape () doesn't match the broadcast shape
(3,2)
```

Erreur similaire de "défaut de segmentation"

Par exemple, une erreur survient lors de la conversion du modèle picodet :

```text
I _fold_constant remove nodes = ['Shape_0', 'Gather_4', 'Shape_1', 'Gather_6',
'Unsqueeze_0', 'Concat_8', 'Cast_3']
**Segmentation fault (Core dumped)**
```

Erreur similaire _p_fuse_mul_into_conv

```text
E build: Catch exception when building RKNN model:

……
E build: ValueError: non broadcastable output operand whith shape (1,258,1,256) doesn`t match the
broadcast shape (80256,258,1,256)
```

Comment déterminer si un opérateur est soutenu par RKNN

Effectuez directement la conversion du modèle. Si elle n'est pas prise en charge, une prompte pertinente sera affichée.

Vous pouvez également consulter -006_RKNN2_Supported_Operators_and_Constraints_Reference_V2.5.0.0, qui contient la liste de support opérateur de chaque cadre et les contraintes détaillées de spécification opérateur RKNN.

Demander que l'opérateur Expand ne soit pas pris en charge pendant la conversion

Suggestions:

1) Les versions plus récentes prennent déjà en charge Expand on CPU. Vous pouvez essayer de mettre à jour RKNN-Toolkit2 / RKNPU2 vers la dernière version.

2) Modifier le modèle et utiliser l'opérateur de répétition au lieu de l'opérateur de dilatation.

Demander "Rencontrer des dims non pris en charge dans reducesum" pendant la conversion

Rencontrer des dims non supportés dans le reducesum, dims: 6 apparaît lors de la conversion du modèle, comme suit:

```text
D RKNN: [14:54:19.434] >>>>>> start: N4rknn17RKNNInitCastConstE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn17RKNNInitCastConstE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn20RKNNMultiSurfacePassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn20RKNNMultiSurfacePassE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn14RKNNTilingPassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn14RKNNTilingPassE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn23RKNNProfileAnalysisPassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn23RKNNProfileAnalysisPassE
D RKNN: [14:54:19.434] >>>>>> start: OpEmit
E RKNN: [14:54:19.438] Meet unsupported dims in reducesum, dims: 6
Aborted (core dumped)
```

Actuellement, RKNN ne supporte pas les OP en 6 dimensions. Dans la plupart des cas, seulement 4 dimensions sont prises en charge.

Erreur de conversion causée par des opérations post-traitement telles que NonMaxSuppression

Les opérations post-traitement telles que NonMaxSuppression ne sont pas actuellement supportées par RKNN.

Le sous-graphe post-traitement du graphique peut être supprimé, par exemple:

```text
rknn.load_onnx(model='picodet_xxx.onnx', outputs=['concat_4.tmp_0', 'tmp_16'])
```

La sous-graphique enlevée est traitée séparément du côté du processeur.

Erreur similaire "invalide dilatation forme"

Par exemple, l'erreur suivante se produit lors de la conversion de rvm_mobilenetv3_fp32.onnx :

```text
[E:onnxruntime:, sequential_executor.cc:333 Execute] Non-zero status code
returned while running Expand node. Name:'Expand_294' Status Message: invalid
expand shape

E build: Catch exception when building RKNN model!
E build: Traceback (most recent call last):
E build: File "rknn/api/rknn_base.py", line 1638, in
rknn.api.rknn_base.RKNNBase.build
E build: File "rknn/api/graph_optimizer.py", line 5529, in
rknn.api.graph_optimizer.GraphOptimizer.fold_constant
E build: File "rknn/api/session.py", line 69, in rknn.api.session.Session.run
E build: File "/home/cx/work/tools/Anaconda3/envs/rknn/lib/python3.8/site-
packages/onnxruntime/capi/onnxruntime_inference_collection.py", line 124, in
run
E build: return self._sess.run(output_names, input_feed, run_options)
E build: onnxruntime.capi.onnxruntime_pybind11_state.InvalidArgument:
[ONNXRuntimeError] : 2 : INVALID_ARGUMENT : Non-zero status code returned while
running Expand node. Name:'Expand_294' Status Message: invalid expand shape
```

Comme la valeur d'entrée de downsample_ratio modifie la taille de la fonction intermédiaire du modèle, ce type de graphique est essentiellement un graphique dynamique. Il est recommandé de modifier la logique downsample_ratio du modèle et de ne pas utiliser la valeur d'entrée pour contrôler la forme de la fonction intermédiaire. Si vous devez utiliser la fonction graphique dynamique, après avoir mis à jour RKNN-Toolkit2 à 1.5.2, vous pouvez utiliser la fonction de forme dynamique pour simuler un graphique dynamique (la logique downsample_ratio du modèle doit également être modifiée, et la valeur d'entrée ne doit pas être utilisée pour contrôler la forme de la fonction intermédiaire; actuellement, la fonction de forme dynamique ne prend en charge que le cas où la forme d'entrée est variable).

Demande d'erreur mean_values de rknn.config()

Régler la moyenne/la valeur de la valeur de la valeur de référence à:

```text
rknn.config(mean_values=[128, 128, 128], std_values=[128, 128, 128])
```

Puis une erreur se produit lors de la conversion du modèle:

```text
--> Loading model

transpose_input for input_1: shape must be rank 4, ignored

E load_tflite: The len of mean_values ([128, 128, 128]) for input 0 is wrong, expect 32!
```

La raison peut être que l'entrée du modèle n'est pas des données d'image à 3 canaux (par exemple, la forme de l'entrée est 1x32, des données non images). Dans ce cas:

mean_values / std_values doit être réglé en fonction du nombre de canaux d'entrée.

Si le modèle n'a pas besoin de moyenne/std spécifié, rknn.config() peut omettre mean_values / std_values (moyenne/std est généralement efficace seulement pour l'entrée d'image).

Erreur lorsque le modèle contient des Ops de plus de 4 dimensions (comme 5 ou 6 dimensions)

Lorsque le modèle contient des Ops de plus de 4 dimensions (comme 5 ou 6 dimensions), l'erreur suivante se produit:

```text
E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1580, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/rknn_base.py", line 341, in rknn.api.rknn_base.RKNNBase._generate_rknn

E build: File "rknn/api/rknn_base.py", line 307, in rknn.api.rknn_base.RKNNBase._biild_rknn

E build: IndexError: vector::_M_range_check: __n (which is 4) >= this->size() (which is 4)
```

RKNN ne supporte pas actuellement les OP de plus de 4 dimensions. Vous pouvez supprimer ces nœuds manuellement.

RKNN prend-il en charge la convolution dynamique

Actuellement, les plateformes RK3588/RK3576/RV1126B supportent la convolution dynamique avec le paramètre de groupe défini à 1. D'autres plateformes ne sont pas encore prises en charge.

Erreur "Ne supporte pas le type de données d'entrée 'float16'"

Pour un modèle entraîné en PyTorch dont le poids est de type float16, l'erreur suivante se produit lors de la conversion en RKNN:

```text
--> Building model

E build: Not support input data type 'float16'

W build: ==================== WARN(3) =================

E rknn-toolkit2 version: 1.3.0-11912b58

E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5524, in rknn.api.graph_optimizer.GraphOptimzer.fold_constant

E build: File "rknn/api/load_checker.py", line 63, in rknn.api.load_checker.create_random_data

E build: File "rknn/api/rknn_log.py", line 113, in rknn.api.rknn_log.RKNNLog.e

E build: ValueError: Not support input data type 'float16'!
```

Actuellement, RKNN-Toolkit2 ne supporte pas encore les modèles PyTorch avec le type de poids float16; ils doivent être changés en flotteur32.

Erreurs liées au graphique dynamique

Lors de la conversion d'un modèle, si une erreur similaire à ce qui suit se produit:

```text
E build: ValueError: The Op of 'NonZero' is not support! it will cause the graph to be a dynamic graph!
```

Il indique que le modèle contenant ce OP est un graphique dynamique, et que le modèle doit être modifié manuellement : remplacer le OP par un autre OP ou le supprimer.

RKNN problème de taille du modèle

Une fois la conversion du modèle terminée, le modèle RKNN converti peut être plus grand que le modèle original, ce qui peut même être lié à la forme d'entrée du modèle. Ce phénomène est normal, car le modèle RKNN contient non seulement des informations sur les poids et la structure des graphiques, mais aussi beaucoup d'informations sur la configuration des registres NPU. De plus, pour améliorer l'efficacité du temps d'exécution, des opérations telles que la décomposition OP peuvent être effectuées, ce qui fait que le modèle RKNN est devenu plus grand.

### 5.4.7 Description de l'inférence avec simulateur ou dispositif {#547-description-of-inference-with-simulator-or-device}

Explication de la terminologie

Inférence de simulation : RKNN-Toolkit2 fournit une fonction de simulateur sur la plate-forme Linux x86_64, qui peut effectuer l'inférence du modèle et obtenir des résultats d'inférence sans tableau de développement. (Le résultat de sortie de cette fonction peut ne pas être cohérent avec la fin du tableau. Il est plus recommandé d'inférence avec le tableau de bord ou à bord).

Inférence avec le tableau connecté : Lorsque le tableau est connecté au PC, utilisez l'API Python RKNN-Toolkit2 pour déduire le modèle et obtenir les résultats de l'inférence.

Inférence embarquée : en utilisant l'interface API C de RKNPU2 pour obtenir des résultats d'inférence.

Les résultats de l'inférence du simulateur ne sont pas conformes à ceux du tableau.

Lorsque cela se produit, cela peut signifier que les résultats côté carte sont incorrects.

En raison des différences de matériel et de pilote, le simulateur n'est pas garanti pour obtenir les mêmes résultats exacts que le tableau. Mais si la différence est trop grande, elle est probablement causée par un bug dans le pilote de bord, et le problème peut être renvoyé à l'équipe NPU de RK pour analyse et débogage.

Comment fonctionne l'inférence avec la carte

Lorsque vous utilisez l'inférence avec une carte connectée, RKNN-Toolkit2 communiquera avec la rknn_server du côté de la carte. Pendant la communication, l'entrée du modèle et du modèle sera transmise du côté PC au côté de la carte, puis l'API C RKNPU2 sera appelée pour effectuer l'inférence du modèle. Une fois l'inférence côté carte terminée, les résultats seront envoyés à PC.

Différences entre les résultats de l'inférence avec les conseils d'administration et l'inférence à bord

L'inférence avec le board-connected est implémentée sur la base de l'API C RKNPU2. Théoriquement, les résultats seront cohérents avec les résultats de l'inférence RKNPU2 C API. Lorsqu'il y a une grande différence entre les deux, veuillez confirmer s'il y a une différence dans le prétraitement d'entrée, le type de données et l'arrangement de données ( NCHW , NHWC ).

Il convient de souligner que si la différence est très faible, c'est un phénomène normal. Des différences peuvent survenir dans l'utilisation de différentes bibliothèques pour lire des images, convertir des types de données, etc.

Inférence à bord est plus rapide que l'inférence avec le tableau

Comme l'inférence avec le tableau implique des processus de copie et de transmission de données supplémentaires, la performance n'est pas aussi bonne que l'inférence de bord avec l'API C RKNPU2. Par conséquent, la performance réelle de l'inférence de NPU est soumise à l'inférence de bord avec l'API C RKNPU2.

Obtenir le journal avec plus de détails

Lorsque l'inférence est liée à la carte, l'initialisation et l'inférence du modèle sont principalement effectuées sur la carte de développement, et l'information du journal est principalement générée à l'extrémité de la carte.

Pour obtenir des informations spécifiques de débogage côté carte, vous pouvez entrer le système d'exploitation de la carte de développement par le port série. Ensuite, exécutez les deux commandes suivantes pour définir les variables d'environnement pour obtenir des journaux. Gardez la fenêtre de port série non fermée, puis effectuez une inférence avec le panneau connecté. À ce moment, le message d'erreur sur le côté du tableau sera affiché sur la fenêtre de port série:

```text
export RKNN_LOG_LEVEL=5

restart_rknn.sh
```

Explication de la disposition des données pour l'inférence par lots

La mise en page des données d'entrée pour rknn.inference pendant l'inférence peut être configurée comme NCHW ou NHWC, spécifiée par 1data_format='NCHW' ou data_format='NHWC' . La valeur par défaut est NHWC.

Dans rknn-toolkit2, les modèles ONNX avec entrées 4D sont généralement au format NCHW par défaut lors de la conversion. Cependant, lorsque l'on effectue une inférence en utilisant RKNN, la mise en page d'entrée par défaut est NHWC, et la trousse convertit en interne les données de NCHW en NHWC. Si data_format='NCHW' est explicitement défini pendant l'inférence, cette conversion par défaut est ignorée et les données d'entrée sont utilisées au format NCHW.Pour des exemples spécifiques, reportez-vous à la discussion dans ce numéro GitHub"https://github.com/airockchip/rknn-toolkit2/issues/220”.

### 5.4.8 Question commune concernant l'évaluation des modèles {#548-common-issue-about-model-evaluation}

La précision quantifiée du modèle n'est pas aussi bonne que prévu

Voir le chapitre 5.1 du présent document.

Quels cadres de modèles quantifiés sont pris en charge

Les versions RKNN-Toolkit2 1.4 et suivantes prennent en charge les modèles quantifiés des frameworks TensorFlow, TensorFlow Lite et PyTorch.

Impossible de se connecter au périphérique lors du débogage relié à la carte

L'erreur suivante se produit lors de l'analyse de précision liée à la carte ( rknn.accuracy_analysis() ) :

```text
  E accuracy_analysis: Connect to Device Failure (-1)

  E accuracy_analysis: Catch exception when init runtime!

  E accuracy_analysis: Traceback (most recent call last):

  E accuracy_analysis: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E accuracy_analysis: File "rknn/api/rknn_runtime.py", line 194, in
rknn.api.rknn_runtime.RKNNRuntime.__init__

  E accuracy_analysis: File "rknn/api/rknn_platform.py", line 331, in rknn.api.rknn_platform.start_ntp_or_adb
```

Ou l'erreur suivante se produit lors de l'inférence liée au tableau ( rknn.inference ) :

```text
I target set by user is: rk3568
I Starting ntp or adb, target is RK3568
I Device [0c6a9900ef4871e1] not found in ntb device list.
I Start adb...
I Connect to Device success!
I NPUTransfer: Starting NPU Transfer Client, Transfer version 2.1.0
(b5861e7@2020-11-23T11:50:36)
D NPUTransfer: Transfer spec = local:transfer_proxy
D NPUTransfer: ERROR: socket read fd = 3, n = -1: Connection reset by peer
D NPUTransfer: Transfer client closed fd = 3

E RKNNAPI: rknn_init, server connect fail! ret = -9(ERROR_PIPE)!
E init_runtime: Catch exception when init_runtime!
E init_runtime: Traceback (most recent call last):
E init_runtime: File "rknn/api/rknn_base.py", line 2001, in
rknn.api.rknn_base.RKNNBase.init_runtime
E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in
rknn.api.rknn_runtime.RKNNRuntime.build_graph
E init_runtime: Exception: RKNN init failed. error code:
RKNN_ERR_DEVICE_UNAVAILABLE
```

La cause peut être que le service RKNN Server n'est pas démarré sur le tableau. Veuillez exécuter le service RKNN Server sur la carte conformément aux instructions pertinentes du 1.2.2.

Lors du débogage connecté au tableau, rknn_init échoue et retourne -6 ou une erreur non valide du modèle

Le message d'erreur est le suivant:

```text
E RKNNAPI: rknn_init, msg_load_ack fail, ack = 1(ACK_FAIL), expect 0(ACK_SUCC)!

D NPUTransfer: Transfer client closed, fd = 4

E init_runtime: Catch exception when init runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 2011, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

Cette erreur se produit généralement dans les situations suivantes:

Lors de la génération du modèle RKNN, différentes versions de RKNN-Toolkit2 et les pilotes ont des relations correspondantes. Il est recommandé de mettre à niveau RKNN-Toolkit2 / RKNPU2 et le firmware du tableau de développement aux dernières versions.

target_platform n'est pas correctement réglé. Par exemple, lorsque target_platform dans l'interface rknn.config() n'est pas configuré, le modèle RKNN généré ne peut fonctionner que sur RK3566/RK3568. Pour exécuter sur d'autres plateformes (comme RK3588/RK3588S/RV1103/RV1106/RK3562), vous devez configurer la target_platform correspondante lors de l'appel à l'interface rknn.config().

Si ce problème survient lors de l'inférence dans un conteneur Docker, il se peut que ce soit parce que le processus npu_transfer_proxy sur l'hôte n'ait pas été terminé, causant des exceptions de communication. Vous pouvez quitter le conteneur Docker d'abord, terminer le processus npu_transfer_proxy sur l'hôte, puis entrer le conteneur à nouveau pour exécuter le script d'inférence.

Il peut également y avoir un problème avec le modèle RKNN lui-même. Dans ce cas, vous pouvez vous connecter à la carte de développement via le port série, exécuter restart_rknn.sh après avoir défini la variable d'environnement RKNN_LOG_LEVEL=5 , puis réexécuter le programme, enregistrer les journaux détaillés générés et les renvoyer à l'équipe NPU Rockchip.

Lors du débogage connecté à la carte, rknn_init() échoue et renvoie une erreur non disponible de périphérique

Le message d'erreur est le suivant:

```text
E RKNNAPI: rknn_init, msg_ioctl_ack fail, data_len = 104985, except 102961!

D NPUTransfer: Transfer client closed, fd = 3

E init_runtime: Catch exception when init_runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 1961, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 360, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

La cause de ce problème est assez complexe. Dépannage de la façon suivante :

Assurez-vous que RKNN-Toolkit2 / RKNPU2 et le firmware système du tableau de développement ont été mis à niveau vers les dernières versions. Pour la question de la version de chaque composant, voir 1.2.2.

De plus, assurez-vous que le périphérique est visible dans les deux appareils adb et rknn.list_devices() , et que la cible et device_id de rknn.init_runtime() sont correctement configurées.

L'erreur "Invalid RKNN model version 6" se produit dans Runtime

Runtime signale l'erreur suivante :

```text
  Loading model …

  E RKNN: [09:13:25.728] 6, 1

  E RKNN: [09:13:25.728] Invalid RKNN model version 6

  E RKNN: [06:28:39.049] rknn_init, load model failed!

  Exception: RKNN init failed. error code: RKNN_ERR_FAIL
```

Cause:

La version modèle est incompatible avec le RKNN Runtime.

Suggestion :

Consultez la compatibilité de la version dans la section 16.1 pour mettre à niveau le modèle correspondant et les versions Runtime, ou directement les deux à la dernière version en même temps.

L'erreur "format RKNN invalide" se produit dans Runtime

Runtime signale l'erreur suivante :

```text
Loading model …

E RKNN: [06:28:39.048] parseRKNN from buffer: Invalid RKNN format!

E RKNN: [06:28:39.049] rknn_init, load model failed!

rknn_init error ret=-1
```

Cause:

1) Le target_platform de rknn.config() pendant la conversion du modèle peut être mal défini ou non (si ce n'est pas défini, la valeur par défaut est RK3566).

2) La version Runtime est incompatible avec la RKNN-Toolkit2.

Suggestion :

1) Réglez la bonne target_platform .

2) RKNN-Toolkit2 et Runtime doivent être mis à jour ensemble pour la même version.

Le temps écoulé de rknn.inference() est incompatible avec la vitesse théorique de rknn.eval_perf()

Comme rknn.inference() effectue une inférence connectée par carte via PC + adb, il y a des données fixes de transmission de frais généraux, donc il est incompatible avec la vitesse théorique de rknn.eval_perf() .

Pour un taux de trame plus réaliste, il est recommandé de tester directement sur le tableau de développement en utilisant l'API C RKNPU2.

Prise en charge multi-lots de rknn.inference()

Dans les versions RKNN-Toolkit2 1.4.0 et suivantes, le nombre d'images d'entrée peut être spécifié lors de la construction du modèle RKNN. Pour une utilisation détaillée, reportez-vous à la description de l'interface rknn.build dans le manuel d'API RKNN-Toolkit2.

De plus, lorsque rknn_batch_size est supérieur à 1 (par exemple égal à 4), l'inférence de Python doit être modifiée de :

```text
outputs = rknn.inference(inputs=[img])
```

à:

```text
img = np.expand_dims(img, 0)

img = np.concatenate((img, img, img, img), axis=0)

outputs = rknn.inference(inputs=[img])
```

Pour un exemple complet, veuillez vous référer à: exemples/fonctions/multi_batch/

Lancer plusieurs modèles RKNN

Lors de l'exécution de deux ou plusieurs modèles, vous devez créer plusieurs objets RKNN. Un objet RKNN correspond à un modèle, semblable à un contexte. Chaque modèle initialise le modèle, effectue l'inférence et obtient les résultats de l'inférence dans son propre contexte, sans interférer entre eux. Ces modèles fonctionnent en série sur le NPU.

L'inférence du modèle prend très longtemps et les résultats sont erronés

Si l'inférence prend plus de 20s et que les résultats sont erronés, c'est généralement un bug NPU Hang dans le NPU. Si vous rencontrez ce problème, vous pouvez essayer de mettre à jour RKNN-Toolkit2 / RKNPU2 à la dernière version.

Les résultats d'inférence liés au tableau sont erronés lorsque l'entrée du modèle est tridimensionnelle

Lorsque l'entrée du modèle est tridimensionnelle, il peut arriver que les résultats de simulation du simulateur soient corrects tandis que les résultats d'inférence liés au tableau sont erronés. La cause peut être que le support de l'unité NPU actuelle pour l'entrée tridimensionnelle n'est pas encore terminé; le support tridimensionnel sera amélioré plus tard.

Suggestion :

Changez l'entrée du modèle en 4 dimensions en premier.

Essayez de mettre à jour RKNN-Toolkit2 / RKNPU2 vers la dernière version.

Les résultats de l'inférence liée au conseil sont erronés et incohérents chaque fois

Après la conversion d'un modèle ONNX en RKNN, les résultats de simulation de Simulator sont corrects et cohérents à chaque fois, mais les résultats d'inférence liés au tableau sont erronés et incohérents à chaque fois. Ce type de problème peut être causé par un bug dans le pilote du noyau NPU sur le tableau. Dans ce cas, le pilote du noyau NPU sur le tableau doit être mis à jour, et la dernière RKNN-Toolkit2 / RKNPU2 doit également être mise à jour.

Dégradation de l'exactitude lorsque le modèle contient de nombreux OP Redimensionner

Lorsqu'il y a beaucoup de Redimensionnement OP dans le modèle ONNX, la précision se dégrade après conversion en RKNN. Les causes possibles sont les suivantes :

1) La dégradation de la précision est due au fait que le NPU ne supporte pas actuellement Redimensionnement de niveau matériel (il sera supporté plus tard), et que l'outil de conversion convertit Redimensionner en ConvTranspose , ce qui entraîne une légère perte de précision.

2) Si le modèle a plusieurs opérations Redimensionner en série, trop d'erreurs accumulées peuvent causer une baisse de précision plus importante.

Suggestion :

1) À l'heure actuelle, essayez d'éviter l'utilisation de Redimensionnement (p. ex., le changement de taille pour ConvTransposer avant la formation)

2) Vous pouvez ajouter le paramètre optimization_level=2 à rknn.config() . Dans ce cas, la Resize Op fonctionne sur le processeur et la précision ne tombera pas, mais les performances se dégraderont.

Les résultats d'inférence sont tous nan après que do_quantization est réglé à False

Lorsque do_quantization dans l'interface rknn.build() est réglé à True , les résultats d'inférence sont normaux, mais après qu'il est réglé à False , tous les résultats d'inférence deviennent nan . La cause peut être que lorsque do_quantization=False , le type de calcul du modèle RKNN est fp16, mais la plage de sortie des couches intermédiaires du modèle (comme la convolution) peut dépasser la plage de fp16 (65536) (par exemple -51597~75642).

Suggestion :

Pendant la formation, assurez-vous que les sorties des couches intermédiaires ne dépassent pas la plage de représentation de fp16 (ce problème est généralement résolu par l'ajout d'une couche BN).

Les résultats du modèle QAT et du modèle RKNN sont incohérents

Un modèle de classification a été formé avec QAT dans le cadre PyTorch et converti en modèle RKNN. En effet, l'insertion de ce modèle avec PyTorch et RKNN donne des résultats différents. La cause peut être que l'inférence PyTorch n'a pas défini le moteur='qnnpack', parce que la méthode d'inférence RKNN est plus proche de qnnpack.

Comment obtenir l'utilisation de la mémoire lorsque le modèle est en cours d'exécution

Vous pouvez utiliser l'interface rknn.eval_memory(). Il y a un élément Total dans le journal de sortie, qui est l'utilisation totale de la mémoire.

Différence de données de performance lorsque le paramètre perf_debug de rknn.init_runtime() est activé ou désactivé lors de l'évaluation des performances

Lorsque perf_debug est activé, un code de débogage est ajouté pour recueillir les informations de chaque calque, et certains mécanismes parallèles peuvent être désactivés, de sorte que le temps écoulé est plus long que lorsque perf_debug=False .

Le but principal de permettre à perf_debug est de vérifier si le modèle a des couches qui représentent une grande proportion du temps écoulé, et d'utiliser cela comme base pour la conception d'un plan d'optimisation.

L'environnement utilise le docker. L'inférence liée au conseil a déjà fonctionné, mais après avoir redémarré, l'inférence est bloquée à l'étape de l'initialisation de l'environnement ?

Parce que lorsque Docker redémarre, npu_transfer_proxy est laissé dans un état similaire à une sortie anormale, le serveur RKNN de la carte de développement ne peut pas détecter que la connexion hôte a été déconnectée. Dans ce cas, vous devez redémarrer la carte de développement pour réinitialiser l'état de connexion du serveur RKNN.

### 5.4.9 FAQ sur l'utilisation de l'API C {#549-c-api-usage-faq}

rknn_outputs_release() va-t-il libérer le tableau rknn_output ?

rknn_outputs_release() est appelé en conjonction avec rknn_outputs_get() . Il ne libère que le tampon dans le tableau rknn_output. Une situation similaire existe avec rknn_destroy_mem() .

Comment rknn_create_mem crée-t-il une mémoire avec une taille appropriée?

Pour l'entrée, le principe général est : s'il s'agit d'un modèle RKNN quantifié, rknn_create_mem() utilise le size_with_stride de rknn_tensor_attr pour attribuer la mémoire ; s'il s'agit d'un modèle non quantifié, rknn_create_mem() utilise le n_bytes_type * n_elems pour attribuer la mémoire.

Pour la sortie, rknn_create_mem() utilise le n_bytes_type * n_elems pour attribuer la mémoire.

Comment remplir les données d'entrée?

Si vous utilisez l'API générale, pour l'entrée 4 dimensions, fmt est NHWC, c'est-à-dire que l'ordre de remplissage des données est [batch, hauteur, largeur, canal]. Pour les entrées non 4D, fmt est UNDEFINED , ce qui signifie que les données sont remplies selon la forme originale du modèle.

Si vous utilisez l'API à copie zéro, pour l'entrée 4D, fmt peut être NHWC/NC1HWC2 . Pour savoir comment remplir les données lorsque fmt=NC1HWC2 , veuillez consulter le chapitre "RKNN Runtime Zero Copy". Pour les entrées non 4D, fmt est UNDEFINED , ce qui signifie que les données sont remplies selon la forme originale du modèle.

Comment utiliser pass_through ?

Le format de données d'entrée est obtenu par la commande RKNN_NATIVE_INPUT_ATTR de rknn_query() . S'il s'agit d'une forme à 4 dimensions : Pour les valeurs de canal 1, 3 et 4, la mise en page nécessite l'utilisation de NHWC, et d'autres valeurs de canal nécessitent l'utilisation de NC1HWC2 ; s'il s'agit d'une forme non à 4 dimensions, il est recommandé de spécifier la mise en page comme UNDEFINED .

En outre, en mode pass_through, les modèles quantifiés spécifient généralement le dtype de la tension d'entrée comme INT8, et les modèles non quantifiés spécifient habituellement le dtype de la tension d'entrée comme FLOAT16.

Comment faire face à l'erreur "défaut de soumettre"?

Si l'erreur se produit dans la première couche de convolution et que l'interface à copie zéro est utilisée, la cause possible est l'allocation insuffisante de mémoire pour le tenseur d'entrée. Dans ce cas, size_with_stride dans l'attribut tensor doit être utilisé pour attribuer la mémoire.

Si l'erreur se produit dans la couche NPU centrale, la raison possible est que la configuration du modèle est incorrecte. Pour le moment, vous pouvez trouver le dernier lien SDK dans le journal des erreurs. Il est recommandé de mettre à jour la dernière chaîne d'outils ou d'assigner ce calque au CPU lors de la conversion du modèle RKNN.

Comment traiter l'erreur "Meet unsupport xxx operator"?

Lorsqu'une erreur similaire se produit lors de l'exécution de la démo sur le panneau, c'est généralement parce que l'exécution (librknnrt.so) de la fin du tableau ne supporte pas cet opérateur. Il est recommandé que les utilisateurs mettent à jour la chaîne d'outils RKNN en première version, puis convertissent le modèle à nouveau, et re-réexécutent la démo sur le tableau.

Si la même erreur se produit encore dans la dernière chaîne d'outils, l'utilisateur doit ajouter l'implémentation de l'opérateur par lui-même. Vous pouvez consulter le chapitre 4.2.1 pour personnaliser l'implémentation de l'opérateur, ou le signaler à l'équipe RKNN par Redmine.

Indique si le modèle de forme dynamique supporte l'utilisation de la mémoire attribuée à l'extérieur dans le processus de copie zéro

Les versions avant 1.6.0 ne le supportent pas. Les versions ultérieures commencent à prendre en charge en utilisant le drapeau RKNN_FLAG_MEM_ALLOC_OUTSIDE pour initialiser le contexte.

Accès aux performances pour l'OP personnalisé sur l'exécution

Ceci peut être réalisé en réglant RKNN_LOG_LEVEL=4 ou plus, puis en exécutant la démo test c api, qui va imprimer les performances de chaque calque, y compris l'op personnalisé.

Note : Le temps de performance pour l'op personnalisé implique des choses à faire pendant la fonction de calcul de rappel. Par exemple, les ops GPU personnalisés comprendraient le coût de temps pour la fonction clImportMemoryARM, la conversion pour la mise en page des données et le type de données (entrées et sorties) et le temps de fonctionnement final du noyau GPU OpenCL.

## 5.5 Ressources connexes {#55-related-resources}

RKNN: https://github.com/airockchip/rknn-toolkit2

RKNN_Model_Zoo: https://github.com/airockchip/rknn_model_zoo

RGA: https://github.com/airockchip/librga

{% endraw %}
