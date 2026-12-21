---
title: RKNN2 SDK V2.5.0 · Quantification, quantification hybride et QAT
description: RKNN2 SDK V2.5.0 · Quantification, quantification hybride et QAT · Série complète de guides de développement
excerpt: Quantification, quantification hybride et QAT
translation_key: rknn-v250-sdk-guide-quantization
slug: rknn-v250-sdk-guide-quantization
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

**RKNN2 SDK V2.5.0 · 5/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

**Quantisation, quantification hybride et QAT**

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

## 2.2 Quantification du modèle {#22-model-quantization}

### 2.2.1 Concepts de base de la quantification {#221-basic-concepts-of-quantization}

#### 2.2.1.1 DÉFINITION DE QUANTISATION {#2211-quantization-definition}

La quantisation du modèle se réfère à la conversion des paramètres flottants ou des valeurs d'activation d'un modèle d'apprentissage profond en représentations à points fixes, comme la conversion de FP32 en INT8. Quantification réduit l'utilisation de la mémoire et permet la compression du modèle et l'accélération de l'inférence, mais elle introduit généralement un certain degré de perte de précision.

Selon la forme de la fonction de cartographie entre les valeurs de point flottant et les nombres de points fixes, la quantisation peut être divisée en quantification linéaire et en quantification non linéaire. Les méthodes courantes de quantification non linéaire comprennent la quantisation exponentielle, la quantification du carnet de codes et la quantification linéaire par pièce. RKNN-Toolkit2 prend en charge la quantification linéaire seulement. Dans la quantification linéaire, les intervalles entre les nombres à points fixes sont uniformes; par exemple, la quantisation linéaire INT8 divise la plage de quantification de façon uniforme en 256 valeurs, ce qui explique pourquoi elle est aussi appelée quantification uniforme. Selon que le point zéro de quantification est 0, la quantification linéaire peut être divisée en quantification symétrique et quantification asymétrique. La quantification symétrique est une forme simplifiée de quantification asymétrique; la quantisation asymétrique traite généralement mieux les distributions de données non uniformes, de sorte que la quantification asymétrique est plus couramment utilisée dans la pratique.

![Figure 2-2 Quantification symétrique linéaire et quantisation asymétrique linéaire](/assets/images/rknn-v250/sdk-guide/en/p041-figure-01.webp)

Figure 2-2 Quantification symétrique linéaire et quantisation asymétrique linéaire

#### 2.2.1.2 CALCUL DE QUANTISATION {#2212-quantization-calculation}

En prenant comme exemple la quantification asymétrique linéaire, le calcul d'un nombre de points flottants à un nombre de points fixes signé est le suivant:

```text
x_int = clamp(round(x / s) + z; -2^(b-1), 2^(b-1)-1)  (6-1)
```

où $x est le nombre de points flottants, x int est le nombre de points fixes quantifiés, ------ est l'opération ronde à la base, s est le facteur d'échelle de quantification, z est le point zéro quantisation, et b est la largeur du bits de quantification, p.ex. b est 8 pour le type de données INT8; clamp$ est l'opération de troncature, définie comme suit:

```text
clamp(x; a, c) = a, if x < a; x, if a <= x <= c; c, if x > c.  (6-2)
```

La conversion d'un nombre de points fixes en un nombre de points flottants est appelée déquantisation, définie comme suit:

```text
x ≈ x_hat = s × (x_int - z)  (6-3)
```

où xì est aussi appelé le pseudo-quantisé nombre de point flottant. Il est facile de voir que, en raison des opérations d'arrondi et de tronquage dans le calcul de la quantification, xì n'est pas exactement égal à x ; la différence entre eux est appelée l'erreur de quantification.

Laissez la plage de quantification être $(q min,q max) et la plage de troncation être (c min,c max). Les paramètres de quantification s et z$ sont calculés comme suit:

```text
s = (q_max - q_min) / (c_max - c_min) = (q_max - q_min) / (2^b - 1)  (6-4)
```

```text
z = c_max - round(q_max / s) OR z = c_min - round(q_min / s)  (6-5)
```

où la plage de troncation est déterminée par le type de données quantifiées; par exemple, la plage de troncation de INT8 est (-128, 127). La plage de quantification est déterminée par l'algorithme de quantification spécifique. Le réglage z=0 dans les définitions ci-dessus donne la définition de calcul de la quantification symétrique linéaire.

#### 2.2.1.3 GRANULARITÉ DE QUANTISATION {#2213-quantization-granularity}

La granularité quantique définit les paramètres du tenseur à point flottant d'un modèle qui sont quantifiés dans leur ensemble. RKNN-Toolkit2 supporte trois granularités de quantification : Par-Layer / Par- Channel / Group. La quantisation par layer quantifie tous les canaux des poids ou activations d'une couche dans son ensemble, tous les canaux partageant les mêmes paramètres de quantification. La quantisation par canal quantifie chaque canal de sortie des poids d'une couche indépendamment, chaque canal ayant ses propres paramètres de quantification. La quantification de groupe s'applique uniquement aux poids linéaires; en plus de la quantification par canal, les éléments de chaque canal de sortie sont divisés en groupes et chaque groupe est quantifié indépendamment.

![Figure 2-3 Quantification par layer, par canal et par groupe](/assets/images/rknn-v250/sdk-guide/en/p042-figure-01.webp)

Figure 2-3 Quantification par layer, par canal et par groupe

Note : Dans RKNN-Toolkit2, la quantification du groupe et du canal s'applique uniquement aux poids; les activations et les valeurs intermédiaires utilisent toujours la quantification par canal. La quantification de groupe n'est valable que pour les couches linéaires sous w4a16.

#### 2.2.1.4 ALGORITHMES DE QUANTISATION {#2214-quantization-algorithms}

Un algorithme de quantification est un schéma permettant de résoudre la cartographie des tenseurs flottants aux représentations à point fixe à faible bit et leurs paramètres de quantification sous une forme donnée de quantification (par exemple, quantification linéaire). Par mise en œuvre, ils se répartissent en deux catégories : la formation axée sur la quantification et la quantisation post-formation. La formation de type «quantisation-connaissant» et les paramètres de quantification pendant la formation pour améliorer la précision; elle nécessite généralement une compréhension approfondie du pipeline d'entraînement et une grande quantité de données d'entraînement, et est donc rarement utilisée directement dans les chaînes d'outils de déploiement des modèles. La quantification après la formation ne nécessite généralement qu'un petit ensemble de données d'étalonnage, voire aucune, et elle permet d'obtenir des paramètres de quantification à faible coût. RKNN- Toolkit2 prend en charge quatre algorithmes de quantification post-formation : Normal / KL-Divergence / MMSE et GDQ.

### 2.2.2 Aperçu du processus de quantification {#222-overview-of-the-quantization-process}

RKNN-Toolkit2 utilise la quantification post-formation (PTQ): la quantisation est complétée avec la conversion du modèle, via le processus de quantification interne. Le modèle à point flottant est d'abord chargé dans la boîte à outils, et la quantification est effectuée et le modèle RKNN exporté par rknn.config() ─= rknn.load_xxx() ─= rknn.build() ─= rknn.export_rknn() . Le processus global de quantification est le suivant :

```text
Floating-point model ──▶ rknn.config() to configure quantization parameters ──▶
rknn.load_xxx() to load the model ──▶ rknn.build(do_quantization=True, dataset=...)
to quantize and build ──▶ rknn.export_rknn() to export the RKNN model
```

Les éléments clés du processus de quantification et où ils sont configurés:

Type de données de quantification : configuré par quantized_dtype de rknn.config() ; RKNN- Toolkit2 prend en charge w8a8, w4a16, w8a16 et d'autres types de données de quantification (voir 2.2.3.1 Types de données).

Algorithme de quantification : configuré par quantized_algorithm de rknn.config() ; quatre algorithmes de quantification post-formation sont pris en charge : Normal / KL-Divergence / MMSE / GDQ (principes en 2.2.1.4 Algorithmes de quantification, détails en 2.2.3.2 Algorithmes de quantification interne).

granularité de quantification : configurée via quantized_method de rknn.config() ; trois granularités sont supportées : couche (par-Layer) / canal (par-channel) / groupe{SIZE} (Groupe).

Ensemble d'étalonnage de quantification: spécifié via le paramètre de l'ensemble de données de rknn.build() , utilisé pour calculer les paramètres de quantification des activations (voir 2.2.3.3 Préparation des données d'étalonnage).

Quantification hybride : attribue des types de données de plus haute précision à des couches sensibles à la quantification pour atténuer la perte de précision (voir 2.2.4 Quantisation hybride).

Formation en quantisation-concept (QAT) : insère des nœuds de quantification simulée pendant la formation et les paramètres du modèle de fin de mesure; convient aux scénarios où la quantification post-formation ne peut pas répondre aux exigences de précision (voir 2.2.5 Formation en quantification-concept).

### 2.2.3 Processus de quantification interne {#223-internal-quantization-process}

#### 2.2.3.1 TYPES DE DONNÉES {#2231-data-types}

Les types de données de quantification supportés par la quantification interne RKNN-Toolkit2 sont w8a8, w4a16 , w8a16 , w4a8 , w16a16i et w16a16i_dfp , avec une valeur par défaut de w8a8. w4/w8/w16 signifie que les poids sont quantifiés à la largeur correspondante du bit (int4/int8/int16), et a8/a16 signifie que les activations sont quantifiées en int8/float16. Les types de données de quantification sont décrits comme suit:

w8a8 (par défaut): poids en précision quantifiée asymétrique de 8 bits, activations en précision quantifiée asymétrique de 8 bits. Non supporté sur RK2118.

w4a16: poids en précision quantifiée asymétrique 4 bits, activations en précision de point flottant 16 bits. Prise en charge uniquement sur RK3576 / RV1126B.

w8a16: poids en précision quantifiée asymétrique de 8 bits, activations en précision de 16 bits. Seulement pris en charge sur RK3562.

w4a8: poids en précision quantifiée asymétrique 4 bits, activations en précision quantifiée asymétrique 8 bits. Pas encore pris en charge.

w16a16i: poids en précision quantifiée asymétrique 16 bits, activations en précision quantifiée asymétrique 16 bits. Prise en charge uniquement sur RV1103 / RV1106.

w16a16i_dfp: poids en précision de quantification dynamique à 16 bits, activations en précision de quantification dynamique à 16 bits. Prise en charge uniquement sur RV1103 / RV1106.

#### 2.2.3.2 ALGORITHMES DE QUANTISATION INTERNE {#2232-internal-quantization-algorithms}

La quantification interne prend en charge quatre algorithmes de quantification : Normal / KL-Divergence / MMSE / GDQ :

Normal : détermine la plage de quantification directement à partir des valeurs maximales et minimales de point flottant. Il n'introduise aucune erreur de coupure, mais est sensible aux valeurs aberrantes; il est rapide et adapté aux scénarios généraux. La plage de quantification est calculée comme suit:

```text
q_min = min V  (6-6)
```

```text
q_max = max V  (6-7)
```

où V est le tenseur à point flottant.

KL-Divergence : détermine l'intervalle de quantification en comparant les distributions des valeurs en points flottants et en points fixes, en ajustant les seuils et en minimisant la divergence en KL. Il s'adapte mieux aux distributions de données non uniformes et atténue l'impact de quelques valeurs aberrantes; légèrement plus lente que la normale.

```text
argmin_(q_min,q_max) H(Ψ(V), Ψ(V_int))  (6-8)
```

où H(--) est la divergence KL, -(-) est la fonction qui cartographie les données à une distribution discrète, et V int est le tenseur à point fixe quantifié.

MMSE : détermine la plage de quantification en minimisant l'erreur carrée moyenne entre les valeurs de point flottant et les valeurs de point flottant déquantisées. Il atteint généralement une précision plus élevée, mais nécessite plus de calcul; il est plus lent et a une mémoire supérieure en tête. Par rapport à KL-Divergence, il se produit souvent mieux dans des scénarios aberrants.

```text
argmin_(q_min,q_max) ||V - V_hat(q_min,q_max)||_F²  (6-9)
```

où Vì (q min, q max) est la forme quantifiée-déquantize de V, et F est la norme Frobenius.

GDQ: valable uniquement lorsque quantized_dtype est w4a16 ou w8a16; il peut améliorer efficacement la précision de quantification du poids de w4a16 et w8a16. La taille recommandée de l'ensemble de données quantification est de plus de 200 images. Pour plus de détails sur l'algorithme GDQ, reportez-vous à la -03_RKNN2_Toolkit_Python_API_Reference_V2.5.0.

Il est recommandé d'utiliser l'algorithme normal en premier; lorsque des problèmes de précision de quantification se posent, essayez KL-Divergence, MMSE ou GDQ. Pour la quantification w4a16 / w8a16, essayez d'abord l'algorithme GDQ.

#### 2.2.3.3 PRÉPARATION DES DONNÉES D'ÉTABLISSEMENT {#2233-calibration-data-preparation}

Dans le processus de quantification interne, l'ensemble de données d'étalonnage est utilisé pour calculer la plage de quantification des activations. Il devrait couvrir les différentes distributions de données des scénarios d'application réels du modèle; par exemple, l'ensemble de données d'étalonnage d'un modèle de classification devrait contenir des images de différentes catégories de scénarios réels. Un ensemble de données d'étalonnage de 20 ~ 200 images est généralement recommandé, réglable en fonction du temps d'exécution de l'algorithme de quantification; lors de l'utilisation de l'algorithme de quantification GDQ, un ensemble de données d'étalonnage de plus de 200 images est recommandé. Pour d'autres algorithmes de quantification, l'augmentation de la taille de l'ensemble de données d'étalonnage augmente le temps d'exécution mais n'améliore pas nécessairement la précision.

Les données de calibrage de quantification interne prennent actuellement en charge le format de fichier texte : écrivez les chemins des images de calibration (jpg ou png) ou npy dans un fichier .txt, un chemin par ligne :

```text
a.jpg
b.jpg
```

Pour les entrées multiples, séparer les fichiers de chaque entrée avec des espaces :

```text
a0.jpg a1.jpg
b0.jpg b1.jpg
```

#### 2.2.3.4 EXEMPLE DE CONCRET {#2234-concrete-example}

Exemple 1: Exemple de processus de quantification interne ResNet50:

```text
from rknn.api import RKNN

model_path = "resnet50-v2-7.onnx" ## Floating-point ONNX model exported in advance
output_path = 'resnet50-v2-7.rknn'
DATASET_PATH = '../../../datasets/imagenet/ILSVRC2012_img_val_samples/dataset_20.txt'

# Create RKNN object
rknn = RKNN(verbose=False)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[[255*0.485, 255*0.456, 255*0.406]],
           std_values=[[255*0.229, 255*0.224, 255*0.225]],
           target_platform="rk3588",
           quantized_dtype='w8a8', ## "w4a16", "w8a16" etc. are optional (subject to actual platform support)
           quantized_algorithm='normal', ## "MMSE", "KL-Divergence", "GDQ" are optional
           quantized_method='channel',)
print('done')

# Load model
print('--> Loading model')
ret = rknn.load_onnx(model=model_path, inputs=['data'], input_size_list=[[1, 3,
224, 224]])

if ret != 0:
    print('Load model failed!')
    exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset=DATASET_PATH)
if ret != 0:
    print('Build model failed!')
    exit(ret)
print('done')

# Export rknn model
print('--> Export rknn model')
ret = rknn.export_rknn(output_path)
if ret != 0:
    print('Export rknn model failed!')
    exit(ret)
print('done')
```

### 2.2.4 Quantification hybride {#224-hybrid-quantization}

La quantification hybride applique différents types de données de quantification à différentes couches du modèle, en utilisant des types de données de précision supérieure pour représenter des couches qui ne conviennent pas à la quantification, ce qui réduit la perte de précision causée par la quantisation du modèle. Cependant, la quantification hybride introduit des frais généraux supplémentaires et exige de l'utilisateur qu'il détermine le type de données de quantification de chaque couche.

#### 2.2.4.1 UTILISATION DE LA QUANTISATION HYBRIQUE {#2241-usage-of-hybrid-quantization}

Pour mieux équilibrer les performances et la précision, RKNN-Toolkit2 fournit une fonction de quantification hybride. Les utilisateurs peuvent spécifier manuellement si chaque couche doit être quantifiée en fonction des résultats de sortie de l'analyse de précision.

Actuellement, la fonction de quantification hybride prend en charge les utilisations suivantes:

1. Changer les couches quantifiées spécifiées en couches non quantifiées, p.ex. calculez-les en FLOAT16. (Comme la puissance de calcul non quantifiée sur le NPU est inférieure, la vitesse d'inférence diminuera dans une certaine mesure.)

2. Les paramètres de quantification de chaque couche peuvent également être modifiés. (Les paramètres de quantification de modification ne sont pas recommandés.)

#### 2.2.4.2 PROCESSUS D'UTILISATION DE LA QUANTISATION HYBRIQUE {#2242-process-of-hybrid-quantization-usage}

Lorsqu'on utilise la fonction de quantification hybride, elle comporte quatre étapes spécifiques.

1. Chargez le modèle original et générer le fichier de configuration de quantification, le fichier temporaire de modèle et le fichier de données. Le processus d'appel d'interface spécifique est le suivant:

![Figure 2-4 Quantification hybride Étape 1](/assets/images/rknn-v250/sdk-guide/en/p047-figure-01.webp)

Figure 2-4 Quantification hybride Étape 1

1. Modifier le fichier de configuration de quantification généré dans la première étape.

Après avoir appelé l'interface hybrid_quantization_step1 dans la première étape, un fichier de configuration nommé {model_name}.quantization.cfg sera généré dans le répertoire courant. Le format du fichier de configuration est le suivant:

```text
custom_quantize_layers:
  Conv__350:0: float16
  Conv__358:0: float16
  ....
quantize_parameters:
  ....
  FeatureExtractor/MobilenetV2/Conv/Relu6:0:
    qtype: asymmetric_quantized
    qmethod: layer
    dtype: int8
    min:
    - 0.0
    max:
    - 6.0
    scale:
    - 0.023529411764705882
    zero_point:
    - -128
  ....
```

Dans la section "custom_quantize_layers", les utilisateurs peuvent ajouter des calques de quantification personnalisés en spécifiant le nom du tenseur suivi du type de quantification. Cela changera le type d'opération de la couche correspondante au type spécifié. Actuellement, le type de données de quantification disponible est « flooat16 ».

La section "quantize_parameters" contient les paramètres de quantification pour chaque tenseur du modèle. Les paramètres de quantification pour chaque tenseur sont présentés dans le format "tensor_name: quantization_properties_and_parameters". Les valeurs «min» et «max» représentent les valeurs minimales et maximales de la plage de quantification. Les utilisateurs peuvent se référer aux résultats de sortie de l'analyse de précision ou utiliser Netron pour ouvrir le fichier temporaire du modèle nommé {model_name}.model pour afficher les noms correspondants de tenseur de sortie.

1. Générer le modèle RKNN. Le processus d'appel d'interface spécifique est le suivant:

![Figure 2-5 Quantification hybride étape 3](/assets/images/rknn-v250/sdk-guide/en/p049-figure-01.webp)

Figure 2-5 Quantification hybride étape 3

1. Effectuez une inférence en utilisant le modèle RKNN généré à la troisième étape.

Note: Dans le projet RKNN-Toolkit2, sous le répertoire "exemples/fonctions/hybrid_quant", il y a un exemple de quantification hybride. Les utilisateurs peuvent se référer à cet exemple pour effectuer la quantification hybride.

#### 2.2.4.3 QUANTISATION AUTOMATIQUE {#2243-automatic-hybrid-quantization}

Pour faciliter l'utilisation de la quantification hybride et résoudre les problèmes de débordement de modèles, RKNN-Toolkit2 fournit une fonction automatique de quantification hybride. Grâce à l'interface auto_hybrid, les utilisateurs peuvent régler automatiquement le modèle de quantification hybride en fonction des seuils de distance euclidienne et de distance cosinusienne pendant la quantisation du modèle; lorsque le modèle n'est pas quantifié, il vérifie couche par couche si fp16 déborde et convertit les couches débordantes en calcul int16.

Actuellement, la fonction de quantification hybride automatique prend en charge les utilisations suivantes:

1. Lors de la quantification du modèle, le modèle de quantification hybride est automatiquement ajusté en fonction des seuils de distance euclidienne et de distance cosine. Actuellement, seul le réglage automatique de la quantification int8 à fp16 est pris en charge.

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', auto_hybrid=True)
```

Les seuils de distance cosine et de distance euclidienne peuvent être définis par auto_hybrid_cos_thresh et auto_hybrid_euc_thresh dans l'interface de configuration. Le seuil de distance cosinus par défaut est 0,98, et le seuil de distance euclidienne n'est pas activé par défaut. C'est-à-dire que par défaut seuls les opérateurs dont la précision de distance cosinus est inférieure au seuil spécifié sont convertis en fp16, auquel cas le seuil de distance euclidienne n'a aucun effet. Lorsque le seuil de distance euclidienne est activé, les opérateurs dont la distance cosine est inférieure au seuil de distance cosindienne ou dont la distance euclidienne est supérieure au seuil de distance euclidienne sont convertis en fp16.

1. Lorsque le modèle n'est pas quantifié, il vérifie couche par couche si fp16 débordement se produit et convertit les couches débordantes en calcul int16. Dans ce cas, un ensemble de données doit être fourni pour calculer la plage numérique de chaque couche

```text
ret = rknn.build(do_quantization=False, dataset='./dataset.txt', auto_hybrid=True)
```

Les valeurs maximales et minimales de chaque couche sont calculées en fonction de l'entrée donnée. Lorsque la valeur maximale ou minimale dépasse la limite supérieure ou inférieure de fp16, les opérateurs de la couche correspondante sont convertis en int16.

### 2.2.5 Formation sur la quantification et leware (QAT) {#225-quantization-aware-training-qat}

#### 2.2.5.1 INTRODUCTION DE LA QAT {#2251-introduction-to-qat}

Quantization-Aware Training (QAT) est une méthode de formation visant à résoudre le problème de perte de précision dans la quantification à faible débit. La quantification à faible débit peut entraîner une perte de précision, car la conversion de la plage de valeurs des nombres à virgule flottante en nombres à virgule fixe entraîne une perte de précision. Pendant la formation QAT, l'erreur de quantification est intégrée à la fonction perte de formation, permettant la formation d'un modèle avec des paramètres de quantification.

Contrastant avec la Quantification Post Training (PTQ) fournie par RKNN-Toolkit2, les caractéristiques de ces deux méthodes de quantification sont les suivantes :

| Méthode de quantification | Formation secondaire basée sur le cadre initial | Ensemble de données | Régler les paramètres de poids | Fonction perte | Résultats |
| --- | --- | --- | --- | --- | --- |
| Quantification des formations post-formation (PTQ) | Non | Petite quantité de données non marquées | Non | Sans objet | Optimisé |
| Quantification- Formation consciente (QAT) | Oui | Ensemble de données complet sur la formation | Oui | La perte de quantification est incluse dans la fonction de perte de formation. | Lorsqu'il y a des opérateurs qui ne supportent pas la QAT, la performance est légèrement inférieure à PTQ. |

#### 2.2.5.2 PRINCIPLE QAT {#2252-qat-principle}

Pendant la formation QAT, tous les poids sont stockés et les calculs sont effectués en format flottant, ce qui garantit que les fonctions de rétropropagation sont correctes et que le modèle peut être entraîné efficacement. Contrairement à l'entraînement d'un modèle à point flottant, QAT insère des modules FakeQuantize à des emplacements quantifiables dans le modèle pour simuler la perte de précision lors de la conversion des nombres à point flottant en nombres à point fixe. Cela permet à la fonction perte de reconnaître et d'optimiser la quantification, assurant des résultats d'inférence précis lorsque le modèle est converti en un modèle à point fixe.

La formation QAT est largement utilisée et soutenue par des cadres d'inférences. Les utilisateurs peuvent se référer aux liens ci-dessous pour des instructions d'utilisation plus détaillées.

Pytorch - https://pytorch.org/blog/quantization-in-practice/#quantization-aware-training-qat

Paddle - https://paddleslim.readthedocs.io/zh-cn/develop/api_cn/dygraph/quanter/qat.html

Flux de tension - https://www.tensorflow.org/model_optimization/guide/quantization/training

#### 2.2.5.3 LIGNES DIRECTRICES D'UTILISATION DE LA QAT {#2253-qat-usage-guidelines}

Comme le QAT nécessite un code de formation supplémentaire et que le code de certains dépôts à source ouverte peut être incompatible avec la fonction QAT, il est recommandé d'envisager d'utiliser le QAT pour la quantification du modèle seulement lorsque les deux conditions suivantes sont remplies :

1. Effectuer le dépannage de précision de quantification comme décrit au chapitre 5.1 pour confirmer que la fonction PTQ de RKNN ne satisfait pas aux exigences de précision.

2. Essayez de quantifier les hybrides comme décrit au chapitre 2.2.4 pour confirmer que la fonction de quantification des hybrides de RKNN ne satisfait pas aux exigences de précision et de performance.

#### 2.2.5.4 EXEMPLE DE MISE EN ŒUVRE DE LA QAT ET INSTRUCTIONS DE CONFIGURATION {#2254-qat-implementation-example-and-configuration-instructions}

Voici les documents pour les fonctions QAT dans différents cadres. Veuillez consulter la documentation officielle pour une utilisation réelle.

PyTorch: https://pytorch.org/docs/stable/quantization.html (PyTorch a plusieurs jeux d'interfaces de quantification. RKNN prend actuellement en charge les modèles quantifiés générés par l'interface FX, en particulier l'interface prepare_qat_fx et ses interfaces associées.)

Paddle: https://www.paddlepaddle.org.cn/tutorials/projectdetail/3949129#anchor-14

TensorFlow: https://www.tensorflow.org/model_optimization/guide/quantization/training

Prendre PyTorch comme exemple pour démontrer le processus de mise en oeuvre de la TAQ et quelques considérations importantes.

```text
# for 1.10 <= torch <= 1.13
import torch
class M(torch.nn.Module):
    def __init__(self):
        super().__init__()
        self.conv = torch.nn.Conv(3, 8, 3, 1)

    def forward(self, x):
        x = self.conv(x)
        return x

# initialize a floating point model
float_model = M().train()

from torch.quantization import quantize_fx, QConfig, FakeQuantize, MovingAverageMinMaxObserver, MovingAveragePerChannelMinMaxObserver

qconfig = QConfig(activation=FakeQuantize.with_args(observer=
        MovingAverageMinMaxObserver,
        quant_min=0,
        quant_max=255,
        reduce_range=False), # reudece_range -> the default is True

 weight=FakeQuantize.with_args(observer=
      MovingAveragePerChannelMinMaxObserver,
      quant_min=-128,
      quant_max=127,
      dtype=torch.qint8,
      qscheme=torch.per_channel_affine,
      #qscheme->the default is torch.per_channel_symmetric
      reduce_range=False))
qconfig_dict = {"": qconfig}
model_qat = quantize_fx.prepare_qat_fx(float_model, qconfig_dict)

# define the training loop for quantization aware training
def train_loop(model, train_data):
    model.train()
for image, target in data_loader:
    ...
# Run training
train_loop(model_qat, train_loop)

model_qat = quantize_fx.convert_fx(model_qat)
```

Dans le flux de code ci-dessus, sauf pour les ajustements apportés à la configuration qconfig pour le matériel RKNN, toutes les autres opérations sont mises en œuvre selon les indications fournies dans les codes officiels. Il y a deux principales modifications dans le qconfig :

La configuration de quantification d'activation spécifie reduce_range comme Faux. Lorsque reduce_range est Faux, la plage de quantification efficace est de -128 à 127. Lorsque reduce_range est vrai, la plage de quantification efficace est de -64 à 63, ce qui entraîne une performance de quantification plus faible. Le matériel RKNN prend en charge reduce_range comme Faux.

La configuration de quantification du poids spécifie qscheme comme torch.per_channel_affine. La torche par défaut.per_channel_symmetric limite zero_point à 0, mais le matériel RKNN supporte zero_point non-zéro. Par conséquent, torch.per_channel_affine est choisi.

#### 2.2.5.5 OPERATEURS APPUYÉS EN QAT {#2255-supported-operators-in-qat}

En prenant PyTorch comme exemple, pendant le processus QAT, les opérateurs Conv et Linear avec des paramètres de poids sont d'abord quantifiés selon les règles QAT. Ensuite, d'autres opérateurs sont examinés. S'ils respectent les règles de quantification régulières, ils seront quantifiés en quantification régulière. Si un opérateur ne respecte pas les règles QAT et de quantification régulière, il maintiendra la règle de calcul FP32.

Les différents cadres ont des niveaux d'appui différents. Les utilisateurs peuvent consulter les liens suivants pour obtenir des informations plus détaillées sur les opérateurs de quantification supportés en fonction du cadre et de la version qu'ils utilisent:

Pytorch: https://github.com/pytorch/pytorch/blob/main/torch/ao/quantization/quantization_mappings.py

Paddle: https://github.com/PaddlePaddle/Paddle/blob/86df789a567f1285101c57b6e3ada4b952c58f48/pyt hon/paddle/quantization/config.py

Débit de tension: https://www.tensorflow.org/model_optimization/api_docs/python/tfmot/quantization/keras/Quantiz eConfig

#### 2.2.5.6 MAINTENANT LES OPÉRATEURS DE POINT-FLOATING DANS LE MODÈLE DE QAT {#2256-handling-of-floating-point-operators-in-qat-model}

Dans un modèle QAT, lorsqu'un opérateur ne peut pas être quantifié, le calcul en point flottant est utilisé pour ce modèle. Lorsque ces opérateurs sont convertis en modèle RKNN, il y a deux scénarios à considérer.

1. Précédé et suivi par des opérateurs quantifiables:

![Figure 2-6 OP QAT précédé et suivi par des opérateurs quantifiables](/assets/images/rknn-v250/sdk-guide/en/p054-figure-01.webp)

Figure 2-6 OP QAT précédé et suivi par des opérateurs quantifiables

Comme le montre la figure ci-dessus à gauche, l'opérateur gelu dans le modèle original est un opérateur flottant, et les opérateurs conv avant et après qu'il soit des opérateurs quantifiés. Lorsque RKNN- Toolkit2 charge le modèle, il convertit l'opérateur en point flottant entre les deux opérateurs quantifiés en un opérateur quantisé pour améliorer les performances d'inférence, et cette opération n'affecte pas la précision. Après conversion au modèle RKNN, la structure est celle qui apparaît à droite de la figure ci-dessus.

1. Les opérateurs non quantifiables existent avant ou après:

![Figure 2-7 OP QAT précédé et suivi par des opérateurs non quantifiables](/assets/images/rknn-v250/sdk-guide/en/p055-figure-01.webp)

Figure 2-7 OP QAT précédé et suivi par des opérateurs non quantifiables

Comme le montre la figure ci-dessus à gauche, les opérateurs gelu et softmax du modèle original sont des opérateurs à point flottant, et les opérateurs conv avant et après sont des opérateurs quantifiés. Lorsque RKNN-Toolkit2 charge le modèle, car les paramètres de quantification pour gelu et softmax sont manquants, gelu et softmax restent en type flottant. Après conversion au modèle RKNN, la structure est comme montrée à droite de la figure ci-dessus: le modèle RKNN insère un opérateur de déquantisation avant gelu et un opérateur de quantification après softmax, et ces opérateurs de quantification et de déquantisation insérés introduisent tous une consommation de temps supplémentaire.

#### 2.2.5.7 RÉSUMÉ DE L'EXPÉRIENCE DE LA QAT {#2257-summary-of-qat-experience}

1. Configuration de la QAT

Selon les caractéristiques du matériel, la formation QAT nécessite souvent des réglages de configuration pour obtenir de meilleurs résultats. Pour RKNPU, il est recommandé de configurer les paramètres qconfig en se référant aux instructions de code du 2.2.5.4 Exemple de mise en œuvre QAT et Instructions de configuration.

1. Les paramètres de quantification enregistrés dans le modèle peuvent nécessiter un ajustement secondaire

Prenons le sigmoïde comme exemple : les paramètres de quantification enregistrés par l'opérateur sigmoïde dans le modèle peuvent ne pas être ceux qui sont utilisés lors de l'inférence. Dans le code officiel (https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/quantized/cpu/qsigmoid.cpp),, les paramètres de quantification du sigmoïde sont ajustés pendant l'inférence, en réglant min à 0 et max à 1.

Pour ces opérateurs, RKNN-Toolkit2 ajuste leurs paramètres de quantification lors de la conversion des modèles QAT, ce qui rapproche les résultats de l'inférence PyTorch d'origine.

{% endraw %}
