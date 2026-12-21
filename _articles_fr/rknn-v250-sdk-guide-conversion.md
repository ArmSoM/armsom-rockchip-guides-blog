---
title: RKNN2 SDK V2.5.0 · Conversion de modèles et édition ONNX
description: RKNN2 SDK V2.5.0 · Conversion de modèles et édition ONNX · Série complète de guides de développement
excerpt: Conversion de modèles et édition ONNX
translation_key: rknn-v250-sdk-guide-conversion
slug: rknn-v250-sdk-guide-conversion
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

**RKNN2 SDK V2.5.0 · 4/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

** Conversion de modèles et édition ONNEX**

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

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 2. Conversion, quantification et évaluation du modèle {#2-model-conversion-quantization-and-evaluation}

## 2.1 Conversion générale du modèle {#21-general-model-conversion}

RKNN-Toolkit2 offre de riches fonctionnalités, y compris la conversion de modèles, l'analyse des performances, le déploiement et le débogage, etc. Cette section est consacrée à la fonction de conversion du modèle RKNN- Toolkit2. La conversion de modèles est l'une des fonctions principales de RKNN-Toolkit2. Il permet aux utilisateurs de convertir des modèles d'apprentissage profond de différents cadres en format RKNN pour fonctionner sur RKNPU. Le flux de travail global est : préparation du modèle → configuration des paramètres de conversion → chargement et construction du modèle → exportation du modèle RKNN → vérification du résultat de conversion. Les utilisateurs peuvent se référer au diagramme de flux suivant pour comprendre comment effectuer la conversion du modèle.

![Figure 2-1 Le diagramme de conversion du modèle](/assets/images/rknn-v250/sdk-guide/en/p029-figure-01.webp)

Figure 2-1 Le diagramme de conversion du modèle

Actuellement, RKNN-Toolkit2 prend en charge la conversion de modèles pour plusieurs cadres d'apprentissage profond populaires, notamment:

Café

TensorFlow

TensorLite de flot

ONNX

PyTorch

Filet foncé

Les utilisateurs peuvent utiliser les cadres ci-dessus pour former ou obtenir des modèles pré-formés et les convertir en format RKNN, ce qui facilite et rend plus efficace le déploiement et l'inférence sur la plate-forme RKNPU.

### 2.1.1 Préparation du modèle {#211-model-preparation}

L'entrée de la conversion du modèle est le modèle original formé ou exporté de chaque cadre d'apprentissage profond. Terminer les préparations suivantes avant la conversion:

Source du modèle : utilisez un modèle pré-formé formé ou obtenu à partir d'un cadre soutenu par RKNN-Toolkit2 (Caffe / TensorFlow / TensorFlow Lite / ONNX / PyTorch / DarkNet), et assurez-vous que le modèle se situe correctement dans le cadre original.

Informations sur les entrées/sorties : identifiez les noms de nœuds d'entrée/sortie du modèle, les formes d'entrée, les types de données, etc. Certains cadres exigent cette information explicitement lors du chargement (p. ex. Entrées/sorties de TensorFlow / input_size_list, input_size_list de PyTorch ; les API de configuration et de chargement suivantes l'utiliseront.

Vérification du modèle : avant la conversion, il est recommandé d'inspecter la structure du modèle avec des outils tels que Netron pour confirmer que le modèle a été exporté correctement et que ses opérateurs sont supportés ; pour les modèles ONNX, onnxruntime peut d'abord être utilisé pour vérifier que les résultats de l'inférence correspondent au cadre original.

### 2.1.2 Configuration de conversion {#212-conversion-configuration}

Avant la conversion du modèle, les utilisateurs doivent définir certaines configurations pour assurer la justesse et la performance de la conversion du modèle. Les paramètres de configuration peuvent être définis par l'interface rknn.config(), y compris la valeur moyenne d'entrée, la valeur normalisée, la quantification, etc. Voici quelques paramètres de configuration couramment utilisés :

mean_values et std_values sont utilisés pour définir les valeurs moyennes et normalisées de l'entrée. Ces valeurs sont utilisées dans le processus de quantification, et les images n'ont plus besoin d'être moyennes et normalisées pendant l'inférer de l'API C pour réduire le temps de déploiement.

quant_img_RGB2BGR est utilisé pour contrôler si la conversion RGB en BGR doit être effectuée en premier lors du chargement d'une image de quantification pendant la quantisation. La valeur par défaut est false. Cette configuration prend effet pendant la correction de quantification et ne prendra pas effet pendant l'étape d'inférence du modèle. Il doit être traité par les utilisateurs dans le traitement préalable à l'entrée. Veuillez consulter le chapitre 5.4.3 pour des précautions détaillées. Remarque : Lorsque quant_img_RGB2BGR= True, la séquence d'inférence du modèle doit effectuer la conversion RGB2BGR d'abord puis les opérations mean_valuesand std_values plus tard.

target_platform est utilisé pour spécifier la plate-forme cible du modèle RKNN, prenant en charge RV1103, RV1103B, RV1106, RV1106B, RV1126B, RK2118, RK3562, RK3566, RK3568, RK3576 et RK3588 pour le moment.

quantized_algorithm est utilisé pour spécifier l'algorithme de quantification utilisé pour calculer les paramètres quantifiés de chaque couche. Vous pouvez choisir normal, mmse, kl_divergence ou gdq. L'algorithme par défaut est normal. Pour une description détaillée, voir les chapitres 3.1.7, 6.1 et 6.2.

quantized_method prend en charge la couche, le canal ou le groupe{SIZE}, utilisé pour déterminer si les poids de chaque couche partagent les paramètres. La valeur par défaut est canal. Pour plus de détails, voir les chapitres 3.1.7, 6.1 et 6.2.

optimization_level est utilisé pour modifier le niveau d'optimisation du modèle, vous pouvez désactiver certaines ou toutes les règles d'optimisation utilisées dans le processus de conversion du modèle. La valeur par défaut de ce paramètre est 3, qui active toutes les options d'optimisation. Lorsque la valeur est 2 ou 1, certaines options d'optimisation qui peuvent affecter la précision de certains modèles sont désactivées. Lorsque la valeur est 0, toutes les options d'optimisation sont désactivées.

quantized_dtype est utilisé pour spécifier le type de quantification. Actuellement, INT8 pour la quantification asymétrique linéaire est pris en charge, et la valeur par défaut est 'asymmetric_quantized-8'.

custom_string est utilisé pour ajouter des informations de chaîne personnalisées au modèle RKNN, comme les informations de version de la propre itération du modèle, etc. Ces informations peuvent être obtenues en interrogeant RKNN_QUERY_CUSTOM_STRING qui facilite le traitement spécial selon différents modèles RKNN pendant le déploiement. La valeur par défaut est None.

dynamic_input prend en charge l'entrée dynamique et simule la fonction d'entrée dynamique selon plusieurs ensembles de formes d'entrée spécifiées par les utilisateurs. La valeur par défaut est None. Voir le chapitre 4.1.3 pour plus de détails.

Pour plus de spécifications de rknn.config(), veuillez vous référer au manuel - -03_RKNN2_Toolkit_Python_API_Reference_V2.5.0. Seuls certains paramètres communs sont énumérés ci-dessus.

Exemple de code :

```text
rknn.config(
    mean_values=[[103.94, 116.78, 123.68]],
    std_values=[[58.82, 58.82, 58.82]],
    quant_img_RGB2BGR=False,
    target_platform='rk3566')
```

### 2.1.3 Chargement et construction de modèles {#213-model-loading-and-building}

**1. Initialiser l'objet RKNN**

À cette étape, les utilisateurs doivent initialiser d'abord l'objet RKNN, qui est la première étape de tout le workflow:

Utilisez le constructeur RKNN() pour initialiser l'objet RKNN. Les utilisateurs peuvent passer dans les paramètres verbose et verbose_file .

Le paramètre verbeux détermine s'il faut afficher des informations détaillées sur le journal à l'écran.

Si le paramètre verbose_file est défini et que le verbe est True , les informations du journal seront également écrites dans le fichier spécifié.

Exemple de code :

```text
rknn = RKNN(verbose=True, verbose_file='./mobilenet_build.log')
```

**2. Interfaces de chargement du modèle**

Les utilisateurs doivent utiliser l'interface de chargement correspondante pour importer des fichiers modèles à partir de différents cadres. RKNN-Toolkit2 fournit différentes interfaces de chargement, notamment Caffe, TensorFlow, TensorFlow Lite, ONNX, PyTorch, etc. Voici une brève introduction aux interfaces de chargement de chaque cadre :

Interface de chargement du modèle Caffe:

Utilisez l'interface rknn.load_caffe() pour charger un modèle Caffe.

Vous devez fournir le chemin du fichier modèle ( .prototxt suffix) et le chemin du fichier de poids ( .caffemodel suffixe).

Si le modèle a plusieurs couches d'entrée, vous pouvez spécifier l'ordre des noms de couches d'entrée.

Exemple de code :

```text
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt', blobs='./mobilenet_v2.caffemodel')
```

Interface de chargement du modèle TensorFlow:

Utilisez l'interface rknn.load_tensorflow() pour charger un modèle TensorFlow.

Vous devez fournir le chemin de fichier de modèle TensorFlow ( .pb suffixe), les noms de nœuds d'entrée, les formes de noeuds d'entrée et les noms de nœuds de sortie.

Exemple de code :

```text
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
              inputs=['Preprocessor/sub'],
              outputs=['concat', 'concat_1'],
              input_size_list=[[1, 300, 300, 3]])
```

Interface de chargement du modèle TensorFlow Lite:

Utilisez l'interface rknn.load_tflite() pour charger un modèle TensorFlow Lite.

Vous devez fournir le chemin de fichier modèle TensorFlow Lite (.tflite suffixe).

Exemple de code :

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

- Interface de chargement du modèle ONNX : - Utilisez l'interface rknn.load_onnx() pour charger un modèle ONNX. - Vous devez fournir le chemin de fichier du modèle ONNX (.onnx suffixe).

Exemple de code :

```text
ret = rknn.load_onnx(model='./arcface.onnx')
```

Interface de chargement du modèle DarkNet :

Utilisez l'interface rknn.load_darknet() pour charger un modèle DarkNet.

Vous devez fournir le chemin du modèle DarkNet ( .cfg suffix) et le chemin du fichier de poids ( .weights suffix).

Exemple de code :

```text
ret = rknn.load_darknet(model='./yolov3-tiny.cfg', weight='./yolov3.weights')
```

- Interface de chargement du modèle PyTorch : - Utilisez l'interface rknn.load_pytorch() pour charger un modèle PyTorch. - Vous devez fournir le chemin de fichier du modèle PyTorch (.pt suffixe) et le modèle doit être au format torchscript.

Exemple de code :

```text
ret = rknn.load_pytorch(model='./resnet18.pt', input_size_list=[[1, 3, 224, 224]])
```

Les utilisateurs peuvent sélectionner l'interface appropriée pour charger les modèles à partir de différents cadres, afin d'assurer la justesse de la conversion du modèle.

**3. Construire le modèle RKNN**

Après le chargement du modèle original, la prochaine étape consiste à construire le modèle RKNN à travers l'interface rknn.build(). Lors de la construction d'un modèle, les utilisateurs peuvent choisir s'ils doivent effectuer une quantification, ce qui peut réduire la taille du modèle et améliorer les performances sur RKNPU. Les paramètres de l'interface rknn.build() sont les suivants:

do_quantization : ce paramètre contrôle s'il faut quantifier le modèle. Il est recommandé de le mettre à True .

jeu de données: ce paramètre spécifie l'ensemble de données utilisé pour l'étalonnage de la quantification. Le format de l'ensemble de données est un fichier texte.

Exemple de dataset.txt :

```text
./imgs/ILSVRC2012_val_00000665.JPEG
./imgs/ILSVRC2012_val_00001123.JPEG
./imgs/ILSVRC2012_val_00001129.JPEG
./imgs/ILSVRC2012_val_00001284.JPEG
./imgs/ILSVRC2012_val_00003026.JPEG
./imgs/ILSVRC2012_val_00005276.JPEG
```

Exemple de code :

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

### 2.1.4 Exportation du modèle RKNN {#214-exporting-the-rknn-model}

Après avoir construit le modèle RKNN à travers l'interface rknn.build(), les utilisateurs peuvent exporter le fichier modèle RKNN ( .rknn suffixe) à travers l'interface rknn.export_rknn() pour le déploiement ultérieur du modèle. Les paramètres de l'interface rknn.export_rknn() sont les suivants:

export_path : le chemin du fichier modèle exporté.

cpp_gen_cfg : ce paramètre détermine s'il faut générer un exemple de déploiement C++ lors de l'exportation du modèle.

Exemple de code :

```text
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

Une fois le flux de travail de conversion terminé, appelez l'interface release() pour libérer les ressources occupées par l'objet RKNN :

```text
rknn.release()
```

### 2.1.5 Vérification des résultats de conversion {#215-conversion-result-verification}

Après avoir exporté le modèle RKNN, il est recommandé de vérifier le résultat de la conversion:

Vérification de l'inférence du simulateur : sur le PC, lancez l'inférence sur le modèle avec le simulateur via rknn.init_runtime(target=None) ( rknn.inference()), et comparez la sortie avec le résultat de l'inférence du modèle original dans le cadre original (la distance de lacosine peut être utilisée pour vérifier la cohérence) pour confirmer qu'aucune erreur n'a été introduite lors de la conversion.

Vérification de l'inférence connectée au tableau : connectez la carte de développement au PC via USB et lancez l'inférence connectée au tableau via rknn.init_runtime(target=xxx) pour vérifier les résultats sur le matériel NPU réel.

Remarque : Pour des méthodes d'évaluation plus détaillées, comme l'analyse de précision, l'évaluation du rendement et l'évaluation de la mémoire, voir 2.3 Évaluation du modèle.

### 2.1.6 Outil de conversion du modèle: rknn_convert {#216-model-conversion-tool-rknn_convert}

rknn_convert est un ensemble d'outils de conversion de modèles couramment utilisés fournis par RKNN-Toolkit2. En encapsulant les interfaces API ci-dessus, les utilisateurs n'ont besoin que d'éditer le fichier de configuration yml correspondant au modèle pour convertir le modèle par une commande. Voici une commande exemple de la façon d'utiliser l'outil rknn_convert et les paramètres de commande pris en charge :

```text
python -m rknn.api.rknn_convert -t rk3588 -i ./model_config.yml -o ./output_path
```

En utilisant les commandes et paramètres ci-dessus, les utilisateurs peuvent convertir des modèles en format RKNN et enregistrer les modèles convertis sur le chemin de sortie spécifié. Les paramètres de commande pris en charge sont décrits comme suit :

-i: le chemin du fichier de configuration du modèle (.yml).

-o : le chemin de sortie du modèle converti.

-T: target_platform. La plate-forme cible peut être rv1103, rv1103b, rv1106, rv1106b, rv1126b, rk2118, rk3562, rk3566, rk3568, rk3576 ou rk3588.

-e: (Facultatif) Évaluer la consommation de temps et l'utilisation de mémoire du modèle pendant le temps d'exécution connecté à la carte. Entrez -e pour l'activer. Remarque : Assurez-vous de connecter correctement la carte de développement correspondante et de définir target_platform, sinon une erreur sera signalée. Lorsqu'il y a plusieurs appareils, utilisez le paramètre -d pour spécifier l'ID de l'appareil.

-a: (facultatif) Évaluer la précision du modèle rknn généré. Pour permettre l'évaluation de la précision du simulateur, entrez -a "xx1.jpg xx2.jpg". Pour permettre l'évaluation de la précision liée à la carte, utilisez-la avec le paramètre -d.

-v: (facultatif) Précisez s'il faut imprimer des informations détaillées sur le journal à l'écran. Entrez -v pour activer le mode d'impression.

-d: (facultatif) Utilisez -d pour un seul appareil adb, et -d device_id pour plusieurs appareils adb. Interrogez device_id à travers des périphériques adb.

Voici un fichier de configuration yml de référence ( object_detection.yml ) :

```text
models:
   # model output name
   name: object_detection
   # Original model framework
   platform: onnx
   # Model input file path
   model_file_path: ./object_detection.onnx
   # Describe information such as input and output shapes
   subgraphs:
     # model input tensor shape
     input_size_list:
       - 1,3,512,512
     # input tensor name
     inputs:
       - data
     # output tensor name
     outputs:
       - conv6-1
       - conv6-2
       - conv6-3
   # quantification flag
   quantize: true
   # Quantify dataset file path (relative yml path)
   dataset: ./dataset.txt
   configs:
     quantized_dtype: asymmetric_quantized-8
     # rknn.config mean_values
     mean_values: [127.5,127.5,127.5]
     # rknn.config std_values
     std_values: [128.0,128.0,128.0]
     # rknn.config quant_img_RGB2BGR
     quant_img_RGB2BGR: false
     # rknn.config quantized_algorithm
     quantized_algorithm: normal
```

Ce fichier de configuration comprend des informations détaillées telles que le nom du modèle, le cadre utilisé par le modèle original, le chemin du fichier modèle, les informations d'entrée et de sortie et l'opportunité d'effectuer une quantification. Les utilisateurs peuvent modifier le fichier de configuration correspondant en fonction des exigences spécifiques du modèle.

Pour la configuration de conversion du modèle, voir le tableau ci-dessous:

Tableau 2-1 Description des paramètres de configuration de conversion du modèle rknn_convert

| Paramètre | Contenu à remplir |
| --- | --- |
| -nom | Nom de sortie du modèle |
| -plateforme | Le cadre utilisé par le modèle original, supportant tensorflow, tflite, caffe, onnx, pytorch, darknet |
| -model_file_path | Chemin de fichier modèle original, applicable à l'entrée de fichier modèle unique, p.ex.: tensorflow, tflite, onnx, pytorch |
| -quantiser | Indique s'il faut activer la quantification |
| -ensemble de données | Le chemin de fichier de quantification (relatif au chemin de fichier de configuration yml). Cet élément est requis si accuracy_analysis est activé |
| -prototxt_file_path | Quand la plate-forme est caffe, le fichier prototxt du modèle |
| -caffemodel_file_path | Quand la plate-forme est caffe, le fichier caffemodel du modèle |
| -darknet_cfg_path | Quand la plate-forme est darknet, le fichier cfg du modèle |
| -darknet_weights_path | Lorsque la plate-forme est darknet, le fichier de poids du modèle |
| -sous-graphes | Décrit des informations telles que les formes d'entrée et de sortie. Sauf pour les cadres spécifiques, ce paramètre et ses sous-paramètres ne doivent généralement pas être remplis, et les valeurs par défaut du modèle sont utilisées |
| ----input_size_list | Forme du tenseur d'entrée (sous-paramètre) |
| ----inputs | (Sous-paramètre) Le nom du tenseur d'entrée |
| ----outputs | (Sous-paramètre) Le nom du tenseur de sortie |
| -configs | La configuration rknn.config() correspondante |
| ----quantized_dtype | Type de quantification. RKNN_toolkit2: peut être réglé sur [asymmetric_quantized-8]. (Sous-paramètre) Si la valeur par défaut n'est pas saisie, la valeur par défaut est utilisée. |
| ----mean_values | La valeur moyenne de normalisation de l'entrée. Pour un modèle RGB à entrée unique, (sous-paramètre), par exemple [123.675,116.28,103.53]; pour des entrées multiples, par exemple [[123,116,103], [255,255,255]] |
| ----std_values | La valeur de normalisation std de l'entrée. Pour un modèle RGB à entrée unique, p.ex. (sous-paramètre) [58,395,58,295,58,391]; pour des entrées multiples, p.ex. [[127,127,127], [255,255,255]] |
| ----quant_img_RGB2BGR | Contrôle la nécessité de convertir les images d'étalonnage de quantification (sous-paramètre) de RGB en BGR d'abord lors du chargement pour la quantification. La valeur par défaut est Faux |
| ----quantized_algorithm | Algorithme de quantification, sélectionnable à partir de ['normal', 'kl_divergence', 'mmse'], (Souparamètre) par défaut est normal |
| ----quantized_method | Méthode de quantification. Les options RKNN_toolkit2 sont ['layer', 'channel'], par défaut (Subparameter) est canal |
| ----optimization_level | Définit le niveau d'optimisation. La valeur par défaut est 3, ce qui signifie utiliser toutes les options d'optimisation par défaut (sous-paramètre) |
| ----model_pruning | Prunissez le modèle pour réduire la taille du modèle. Par défaut false; défini à true to (Subparameter) active |
| ----quantize_weight | Lorsque le paramètre quantize est faux, réduire la taille du modèle rknn par (sous-paramètre) quantifiant certains poids. Par défaut à false; défini à true pour activer |
| ----single_core_mode | Indique s'il faut générer un modèle mono-cœur seulement, ce qui peut réduire la taille (Sous-paramètre) et la consommation de mémoire du modèle RKNN. La valeur par défaut est Faux. Actuellement en vigueur pour RK3588/RK3576. La valeur par défaut est Faux |

### 2.1.7 Caractéristiques de quantification de la trousse d'outils RKNN2 {#217-quantization-feature-of-rknn-toolkit2}

RKNN-Toolkit2 fournit plusieurs méthodes de quantification et plusieurs algorithmes de quantification, sélectionnés via les paramètres quantized_algorithm et quantized_method dans rknn.config(). Cette section décrit les algorithmes de quantification normaux/MMSE/KL-Divergence couramment utilisés et les méthodes de quantification des couches/canaux; l'algorithme de quantification GDQ et la méthode de quantification du groupe sont décrits dans 2.2.3 Processus de quantification interne. Voici quelques exemples de ces algorithmes de quantification et de méthodes de quantification :

Algorithmes de quantification:

Algorithme de quantification normal : détermine les valeurs maximales et minimales de la plage de quantification directement à partir des valeurs maximales et minimales de points flottants des caractéristiques du modèle (caractère). Il est rapide, mais se produit mal lorsque la distribution des fonctionnalités est déséquilibrée. La taille recommandée de l'ensemble de données quantifiées est généralement de 20 à 100 images.

Algorithme de quantification MMSE : détermine les valeurs maximales et minimales de la plage de quantification en minimisant la perte moyenne-carré-erreur entre les valeurs de point flottant et les valeurs de point flottant quantifié-déquantisé, ce qui peut atténuer la perte de précision de quantification causée par des valeurs aberrantes importantes dans une certaine mesure. Il utilise l'itération par force brute et est plus lent, mais atteint généralement une précision supérieure à la normale. La taille recommandée de l'ensemble de données de quantification est généralement d'environ 20-50 images, qui peuvent être ajustées en fonction du temps de quantification.

Algorithme de quantification KL-Divergence : abstraction des valeurs flottantes et fixes des caractéristiques du modèle en deux distributions, actualise les distributions en ajustant les seuils et détermine les valeurs maximales et minimales de la gamme de quantification en mesurant la similitude des deux distributions avec la divergence KL. Il faut plus de temps que la normale, mais beaucoup moins que mmse, et peut obtenir une bonne amélioration dans certains scénarios (distribution inégale des fonctionnalités). La taille recommandée de l'ensemble de données quantifiées est généralement de 20 à 100 images.

Méthodes de quantification:

Méthode de quantification des couches : quantifie tous les canaux d'une même couche réseau dans son ensemble; tous les canaux partagent les mêmes paramètres de quantification.

Méthode de quantification des canaux : quantifie chaque canal de sortie d'une même couche réseau indépendamment ; chaque canal a ses propres paramètres de quantification. En général, la méthode Channel obtient une précision plus élevée que la méthode Layer.

Selon l'effet de quantification du modèle et les exigences, les utilisateurs peuvent choisir un algorithme de quantification approprié et la méthode de quantification. Pour plus de détails sur la quantification, voir le chapitre 2.2 (Quantité type).

Algorithme de quantification GDQ: valable uniquement pour w4a16 et w8a16; il peut améliorer efficacement la précision de quantification de poids de w4a16 et w8a16. La taille recommandée de l'ensemble de données quantification est de plus de 200 images. Voir 2.2.3.2 Algorithmes de quantification interne pour plus de détails.

### 2.1.8 Taille du modèle {#218-model-pruning}

La taille du modèle peut généralement être divisée en deux méthodes : la taille perdue et la taille sans perte. La taille du modèle de RKNN-Toolkit2 est la taille sans perte, ce qui signifie qu'elle peut réduire la taille du modèle et la quantité de calcul sans dégrader la précision flottante du modèle. Et la précision quantifiée du modèle peut même être améliorée.

Cependant, tous les modèles ne peuvent pas être utilisés pour la taille sans perte. La taille sans perte est basée sur le degré de dispersion des poids du modèle pour éliminer certains poids et canaux caractéristiques qui n'ont aucun impact sur le modèle, les résultats pour réduire la taille et le calcul du modèle Après que la configuration de taille du modèle est activée (définir le paramètre model_pruning de rknn.config() à True), le modèle sera automatiquement taillé en fonction du degré de sparsification du poids lors de la conversion du modèle.

Si le modèle est taillé avec succès, les résultats seront imprimés comme suit :

```text
I model_pruning results:

I Weight: -1.12145 MB (-6.9%)

I GFLOPs: -0.15563 (-13.4%)
```

Parmi les poids coupés 1.12145 MB (pour 6,9 %), le calcul du modèle a été réduit de 0,15563 GFLOP (pour 13,4 %).

Si la taille échoue en raison de la sparité insuffisante du modèle, aucun traitement ne sera effectué (et les informations ci-dessus ne seront pas imprimées), donc cette configuration n'affectera pas la conversion normale du modèle.

### 2.1.9 Édition du modèle ONNX {#219-onnx-model-editing}

Certains modèles peuvent avoir des opérations redondantes après avoir été convertis au modèle RKNN. Il est courant que des opérations redondantes de remodelage et de transposition existent aux nœuds d'entrée et de sortie du modèle, ce qui affecte les performances d'inférence du modèle RKNN. RKNN-Toolkit2 fournit l'interface onnx_edit, qui est utilisée pour modifier les définitions des dimensions d'entrée et de sortie du modèle ONNX, de sorte que le modèle onnx ajusté puisse être converti en un modèle RKNN avec de meilleures performances et réduire les redondances de reformage et de transposition des ops.

#### 2.1.9.1 DESCRIPTION INTERFACE {#2191-interface-description}

Exemple d'utilisation :

```text
from rknn.utils import onnx_edit
ret = onnx_edit(model = './concat_block.onnx',
  export_path = './concat_block_edited.onnx',
  inputs_transform = {'k_in': 'a,b,c,d->1,ad,b,c'},
  outputs_transform = {'k_cache': 'a,b,c,d->1,ab,c,d'},
  dataset = './dataset.txt'
)
```

Le modèle remplit le modèle à modifier, qui est un paramètre requis.

Export_path remplit le chemin de génération du nouveau modèle, qui est un paramètre requis.

Inputs_transform remplit le dictionnaire de la formule de transformation du noeud d'entrée, la clé est le nom du nœud et la valeur est la formule de transformation. Il s'agit d'un paramètre optionnel et par défaut vers un dictionnaire vide.

Outputs_transform remplit le dictionnaire de la formule de transformation du noeud de sortie. Il s'agit d'un paramètre optionnel et par défaut vers un dictionnaire vide.

Dataset remplit le fichier de chemin de la saisie des données. Les exigences de format de fichier sont conformes aux exigences de l'interface rknn.build pour l'ensemble de données. Après avoir rempli, l'interface onnx_edit va non seulement ajuster les définitions d'entrée et de sortie du modèle, mais aussi ajuster les données correspondantes dans l'ensemble de données, et générer de nouvelles données de l'ensemble de données dans le répertoire au même niveau que export_path, qui peuvent être utilisées pour la vérification et la quantification du nouveau modèle. Il s'agit d'un paramètre optionnel et est vide par défaut.

#### 2.1.9.2 DESCRIPTION DE LA FORMULE DE TRANSFORMATION {#2192-transformation-formula-description}

Les inputs_transform et outputs_transform de l'interface onnx_edit doivent être remplis de formules de transformation. La définition de la formule de transformation est semblable à celle de l'opérateur einsum. Par exemple, la formule « a,b,c,d-&gt;1,ad,b,c» fait référence à la transformation des dimensions originales en «a,b,c,d». Les règles pour remplir la formule de transformation sont les suivantes:

Doit être composé de deux parties de caractères, séparées par '-&gt;'. Le côté gauche est la forme originale du caractère, et le côté droit est la forme transformée du caractère.

Les symboles de la forme du caractère ne peuvent être que [a-z] ou ',' '1'. Sauf pour '1', les autres caractères de forme numérique ne sont pas supportés. La raison est que les mêmes caractères numériques ne peuvent pas déterminer le contexte de transposition.

Les caractères [a-z] sont considérés comme indépendants et n'ont pas de relation séquentielle, c'est-à-dire que 'a,b-&gt;b,a' et 'c,a-&gt;a,c' représentent la même transformation

La forme originale du caractère sur le côté gauche de l'équation est séparée en n parties par ','. Le nombre de n doit correspondre aux dimensions du modèle. Par exemple, la définition d'entrée du modèle est [32,4,1,64], et le caractère d'entrée peut être 'a ,b,c,d' ou 'a,b,1,d'

Chaque symbole de la forme originale du caractère, à l'exception de '1', doit exister dans la forme transformée du caractère. Par exemple, 'a,1,c,d-&gt;ac,d,1' est valide, 'a,1,c,d-&gt;ac,1' est invalide, 'd' est manquant

La forme transformée du caractère permet l'insertion de n'importe quel nombre de '1's pour obtenir l'effet d'expansion de dimension, comme 'a,b,c-&gt; a,1,cb,1,1'

La forme originale permet d'utiliser plusieurs lettres et formules d'assignation pour exprimer la division de la forme. Par exemple, la définition initiale de l'entrée est [32,4,1,64], «ab,c,d,qk[a=2,k =8]-&gt;aq,cd,1,kb», ce qui signifie diviser 32 en 2x16, diviser 64 en 8x8, puis effectuer des opérations de transposition et de remodelage. La partie «[ ]» est appelée formule d'assignation, et plusieurs formules sont séparées par des symboles «,». De plus, il est permis qu'un certain caractère dans la fraction ne soit pas attribué une valeur. À ce moment, la forme correspondante sera automatiquement déduite. Par exemple, la formule d'assignation donne seulement a=2, et on sait que ab=32 dans le modèle, alors b=16 est automatiquement déduit; si l'exception de forme inférée signalera directement une erreur. Par exemple, ab=32. Si a=5 est assigné, alors b=6.4, et la dimension doit être un entier. Dans ce cas, une erreur d'exception sera lancée.

#### 2.1.9.3 EXEMPLE DE FORMULE DE TRANSFORMATION {#2193-transformation-formula-example}

Modifier l'entrée tridimensionnelle en entrée 4 dimensions: 'a,b,c-&gt;a,b,1,c'

Modifier l'entrée 5 dimensions en entrée 4 dimensions: 'a,b,c,d,e-&gt;ab,c,d,e'

Effectuer une opération de transposition(0,3,1,2): 'a,b,c,d-&gt;a,d,b,c'

Transposer et fusionner certaines dimensions: 'a,b,c,d-&gt;d,acb,1'

Dimensions fractionnées, transposables, fusionnées: 'a,bc,de,f[b=2,d=4]-&gt;ab,fe,dc,1'

{% endraw %}
