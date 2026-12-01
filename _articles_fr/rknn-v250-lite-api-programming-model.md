---
title: 'RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d''entrée et réutilisation de sortie'
description: 'RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d''entrée et réutilisation de sortie · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d''entrée et réutilisation de sortie'
translation_key: rknn-v250-lite-api-programming-model
slug: rknn-v250-lite-api-programming-model
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plate-forme pour la boîte à outils RKNN Lite2 V2.5.0, Debian 10/11/12 aarch64 et les SoC listés dans la source. Pour une carte ArmSoM, vérifiez la compatibilité SoC, architecture, roue Python, pilote NPU BSP et Runtime. Aucun essai matériel n'a été effectué. La section de chiffrement source énumère plus de plateformes que la table d'installation Lite2 ; les deux sont conservés sans étendre le support de l'appareil Lite2 par inférence.

Adapté des sources locales de la version V2.5.0 chinoise et anglaise, en conservant les numéros de section. Le chinois utilise des chiffres chinois; l'anglais, le russe et l'allemand utilisent des chiffres anglais-source. Les enveloppes PDF, les tableaux et l'indentation de code sont restaurés. Les sorties d'exemple ne sont pas des tests ArmSoM.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN Toolkit Lite2 V2.5.0, partie 1: installation, ResNet18 et conventions de retour](/fr/articles/rknn-v250-lite-api-installation/)

**RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d'entrée et réutilisation de sortie**

[RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle](/fr/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, partie 4: API de recherche d'inférence, de périphérique et de version](/fr/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage](/fr/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 2. Modèle de programmation RKNNLite {#2-rknnlite-programming-model}

RKNNLite est le point d'entrée principal de la boîte à outils RKNN Lite2. Les applications utilisent cet objet pour charger des modèles RKNN, initialiser l'exécution, exécuter l'inférence, les informations de la version de requête et les ressources de publication.

La boîte à outils RKNN Lite2 est destinée au déploiement côté appareil. Un modèle de cadre d'apprentissage profond est d'abord converti en modèle RKNN avec RKNN Toolkit2, puis l'application côté appareil l'exécute via RKNNLite() → load_rknn() → init_runtime() → inférence() → release() .

Comprendre la relation entre le modèle RKNN, l'exécution, les données d'entrée et la configuration NPU Core aide à utiliser les API décrites au chapitre 3.

### 2.1 Cycle de vie des objets {#21-object-lifecycle}

Le cycle de vie typique de la boîte à outils RKNN Lite2 est :

```text
Create RKNNLite object
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
Prepare and preprocess input data
    ↓
inference()
    ↓
Post-process inference results
    ↓
release()
```

où:

RKNNLite() crée un objet RKNNLite et peut activer la logage détaillée via verbose et verbose_file ;

load_rknn() charge le modèle RKNN à partir du chemin spécifié;

init_runtime() initialise l'environnement d'exécution nécessaire à l'exécution du modèle;

inference() exécute l'inférence sur les entrées préparées et retourne les sorties;

release() libère les ressources associées à l'objet RKNNLite.

init_runtime() vérifie si un modèle a été chargé avec load_rknn() et inférence() vérifie si le temps d'exécution a été initialisé. Par conséquent, l'ordre normal d'appel est load_rknn() → init_runtime() → inférence() .

Une structure d'application typique est:

```text
rknn_lite = RKNNLite(verbose=True)

ret = rknn_lite.load_rknn('./model.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)

outputs = rknn_lite.inference(inputs=[input_data])

# Post-process outputs according to the model type.
# ...

rknn_lite.release()
```

Les données d'entrée doivent être préprocédées avant que l'inférence() soit appelée, et data_format doit être configuré en fonction des dimensions d'entrée et de la disposition réelle des données. Après inférence, les sorties nécessitent normalement un post-traitement pour mettre en œuvre la logique d'application de la couche supérieure.

### 2.2 Relation entre le modèle, le temps d'exécution et l'inférence {#22-relationship-between-model-runtime-and-inference}

Le processus de déploiement peut être divisé en étapes suivantes :

Conversion du modèle: utiliser la boîte à outils RKNN2 pour convertir un modèle de cadre d'apprentissage profond en modèle RKNN;

Chargement du modèle: utiliser load_rknn() pour charger le modèle RKNN dans l'objet RKNNLite;

initialisation de l'exécution: utiliser init_runtime() pour initialiser l'environnement d'exécution;

Exécution de l'inférence : utilisez inference() pour obtenir des résultats d'inférence.

La trousse à outils RKNN2 et la trousse à outils RKNN Lite2 servent à différentes étapes :

| Étape | Outil / API | Objectif |
| --- | --- | --- |
| Conversion du modèle | Boîte à outils RKNN2 | Convertir un modèle de cadre d'apprentissage profond en modèle RKNN |
| Chargement du modèle | load_rknn() | Charger un modèle RKNN pour l'exécution côté dispositif |
| Initialisation du temps de fonctionnement | init_runtime() | Initialiser l'environnement Runtime |
| Exécution du modèle | inférence() | Exécuter les sorties d'inférence et de retour |
| Débloquement de ressources | libération() | Release RKNNLite des ressources d'objets après utilisation |

Outre l'API d'inférence, RKNN Toolkit Lite2 fournit également des API de requête de version et de plate-forme:

```text
load_rknn()
    ↓
init_runtime()
    ↓
get_sdk_version()
```

get_sdk_version() ne peut être appelé qu'après que l'exécution ait été initialisée avec succès. Si l'exécution n'a pas été initialisée, l'API ne renvoie aucun . Comme init_runtime() lui-même nécessite qu'un modèle ait été chargé, le débit normal est toujours d'appeler load_rknn(), puis init_runtime() et enfin get_sdk_version() .

list_support_target_platform() interroge sur quelles puces un modèle RKNN spécifié peut fonctionner. Il reçoit un chemin de modèle RKNN à travers le paramètre rknn_model. Si aucun chemin de modèle n'est spécifié, l'API imprime les plateformes de puces actuellement supportées par RKNN Toolkit Lite2 par catégorie.

### 2.3 Données d'entrée, présentation des données et production {#23-input-data-data-layout-and-output}

La signature d'interface courante de l'inférence() est:

```text
inference(
    inputs,
    data_type=None,
    data_format=None,
    inputs_pass_through=None,
    get_frame_id=False,
    reuse_outputs=False
)
```

inputs est la liste des entrées du modèle. Les autres paramètres fournissent le type de données d'entrée, la disposition des données, les paramètres de passage, le comportement du Frame ID pour le mode asynchrone et la configuration de réutilisation de mémoire de sortie.

#### 2.3.1 entrées {#231-inputs}

Les entrées sont utilisées pour passer les données d'entrée du modèle. Son type est liste, et chaque élément de liste est un ndarray. Utilisation typique:

```text
outputs = rknn_lite.inference(inputs=[img])
```

Pour un modèle multi-entrées:

```text
outputs = rknn_lite.inference(
    inputs=[input0, input1]
)
```

Les demandes doivent être traitées avant d'appeler l'API d'inférence.

#### 2.3.2 data_type et data_format {#232-data_type-and-data_format}

data_type spécifie le type de données d'entrée. Les types listés par l'interface courante comprennent int8 , uint8 , int16 , float16 , et float32 . La valeur par défaut est None .

data_format spécifie la disposition des données d'entrée. Les valeurs actuellement supportées sont "nhwc" et "nchw". La valeur par défaut est None . Ce paramètre est passé directement à la logique de réglage d'entrée Runtime, de sorte que l'application doit s'assurer que la valeur correspond à la disposition réelle du tampon d'entrée.

#### 2.3.3 inputs_pass_through {#233-inputs_pass_through}

inputs_pass_through définit le drapeau Pass Through pour chaque entrée. L'interface utilise 0 / 1 pour indiquer les valeurs désactivées / activées, et les valeurs sont fournies sous forme de liste correspondant aux entrées du modèle. La valeur par défaut est None .

#### 2.3.4 get_frame_id {#234-get_frame_id}

get_frame_id par défaut vers False . Quand il est Faux , l'API retourne directement la liste de ndarrays de sortie. Quand c'est True , l'ID de la trame d'exécution est ajouté à la fin de la liste de sortie. Ceci est principalement utilisé en mode asynchrone lorsque les images d'entrée et de sortie doivent être associées.

#### 2.3.5 reuse_outputs {#235-reuse_outputs}

reuse_outputs contrôle la réutilisation de la mémoire du tableau de sortie. La valeur par défaut est Faux , et ce paramètre est une optimisation optionnelle qui ne modifie pas le comportement par défaut.

Lorsqu'il est Faux (par défaut), chaque ndarray de sortie retourné par inference() possède sa propre mémoire et reste valide sur plusieurs appels, conformément au contrat d'API historique. Les demandes peuvent contenir les résultats retournés en toute sécurité.

Quand c'est vrai , l'API retourne directement les vues des tampons de mise en scène réutilisables internes, donc aucune attribution de mémoire importante n'est effectuée par appel. Ceci convient aux boucles d'inférence à long terme où les sorties sont entièrement consommées avant la prochaine inférence. Note : les tableaux retournés seront écrasés par la prochaine inférence() ou l'appel get_outputs(). Si les résultats doivent être conservés, copiez-les avant l'appel suivant (p. ex. np.array(output) ).

#### 2.3.6 Sortie de l'inférence et retour d'échec {#236-inference-output-and-failure-return}

Normalement, inference() retourne une liste des objets ndarray de sortie :

```text
Input ndarray list
        ↓
    inference()
        ↓
Output ndarray list
        ↓
Application post-processing
```

Si l'exécution n'a pas été initialisée, ou si une exception se produit lors de la mise en place des entrées, de l'exécution du modèle ou de la récupération des sorties, l'API ne renvoie aucun . Par conséquent, le code de demande doit vérifier la valeur de retour avant la post-traitement.

### 2.4 Configuration du noyau NPU {#24-npu-core-configuration}

init_runtime() utilise le paramètre core_mask pour configurer le mode de travail NPU Core. La valeur par défaut est RKNNLite.NPU_CORE_AUTO .

RKNNLite définit actuellement les constantes de Masque de base suivantes:

| core_mask | Valeur | Descriptif |
| --- | --- | --- |
| RKNNLite.NPU_CORE_AUTO | 0 | Mode automatique. Valeur par défaut. |
| RKNNLite.NPU_CORE_0 | 1 | Mode 0 de base. |
| RKNNLite.NPU_CORE_1 | 2 | Mode de base 1. |
| RKNNLite.NPU_CORE_2 | 4 | Mode de base 2. |
| RKNNLite.NPU_CORE_0_1 | 3 | Mode combiné Core 0/1. |
| RKNNLite.NPU_CORE_0_1_2 | 7 | Mode combiné Noyau 0/1/2. La description d'interface actuelle marque ceci comme pris en charge uniquement sur RK3588. |
| RKNNLite.NPU_CORE_ALL | 0xffff | Toutes les Noyaux NPU. |

Le code source note que core_mask est valide uniquement pour RK3576 / RK3588. Les combinaisons Core réellement supportées peuvent varier par puce et devraient suivre la validation de Runtime. Si la sélection manuelle de base n'est pas requise, utilisez le RKNNLite par défaut.NPU_CORE_AUTO .

Initialisation typique:

```text
ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

### 2.5 Enquêter sur les API et la publication des ressources {#25-query-apis-and-resource-release}

En plus de l'inférence du modèle, RKNN Toolkit Lite2 fournit le dénombrement des appareils, la requête de version SDK, la requête de plate-forme supportée par le modèle et les API de libération de ressources. Différentes API ont des prérequis différents.

Demande de version SDK

get_sdk_version() est utilisé pour obtenir:

Version d'exécution;

la version pilote;

Information sur la version modèle de RKNN.

La séquence d'appel est :

```text
load_rknn()
    ↓
init_runtime()
    ↓
get_sdk_version()
```

Exemple :

```text
sdk_version = rknn_lite.get_sdk_version()
```

L'exécution doit être initialisée avec succès avant d'appeler cette API ; sinon, l'API ne retourne rien .

Demande de renseignements sur le modèle avec support

list_support_target_platform() interroge les plateformes de puces sur lesquelles un modèle RKNN donné peut fonctionner:

```text
rknn_lite.list_support_target_platform(
    rknn_model='mobilenet_v1.rknn'
)
```

Si rknn_model=Aucune , l'argument est passé directement à la fonction de requête de la plate-forme, qui énumère les plates-formes actuellement supportées par RKNN Toolkit Lite2. Si un chemin de modèle explicitement spécifié n'existe pas, y compris un chemin de chaîne vide, l'API ne renvoie Aucun .

Mise à disposition des ressources

Après avoir terminé les opérations sur un objet RKNNLite, appelez :

```text
rknn_lite.release()
```

Dans le flux de déploiement complet, la libération des ressources intervient après l'inférence du modèle et les opérations de requête connexes :

```text
RKNNLite()
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
inference() / get_sdk_version()
    ↓
release()
```

release() est la dernière étape du cycle de vie de l'objet RKNNLite. Relâchez rapidement les ressources connexes après l'exécution du modèle sur l'objet.

{% endraw %}
