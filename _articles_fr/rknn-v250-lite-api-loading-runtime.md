---
title: 'RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle'
description: 'RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle'
translation_key: rknn-v250-lite-api-loading-runtime
slug: rknn-v250-lite-api-loading-runtime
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

[RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d'entrée et réutilisation de sortie](/fr/articles/rknn-v250-lite-api-programming-model/)

**RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle**

[RKNN Toolkit Lite2 V2.5.0, partie 4: API de recherche d'inférence, de périphérique et de version](/fr/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage](/fr/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 3. Classe RKNNLite {#3-rknnlite-class}

RKNNLite est la classe principale de Python dans la boîte à outils RKNN Lite2. Il fournit l'initialisation des objets, le chargement du modèle RKNN, le dénombrement des appareils, l'initialisation des temps d'exécution, l'inférence du modèle, la requête de version SDK, la requête de plate-forme supportée par le modèle et la publication de ressources.

### 3.1 Initialisation et publication des objets {#31-object-initialization-and-release}

init

| API | La(...) |
| --- | --- |
| Fonction | Initialiser un objet RKNNLite. La logation détaillée peut être contrôlée par verbe et verbose_file. |
| Paramètres | verbose : Indique si l'information détaillée du journal est imprimée à l'écran. |
|  | verbose_file : Spécifie le chemin du fichier journal. Lorsque ce paramètre est défini et que verbose=True, les journaux sont également écrits dans le fichier spécifié. |
| Valeur de retour | Objet RKNNLite. |

Exemple :

```text
# Show detailed logs on screen and save them to inference.log.
rknn_lite = RKNNLite(
    verbose=True,
    verbose_file='./inference.log'
)

# Only show detailed logs on screen.
rknn_lite = RKNNLite(verbose=True)
```

libération

| API | libération |
| --- | --- |
| Fonction | Release ressources utilisées par l'objet RKNNLite après utilisation. |
| Paramètres | Aucun |
| Valeur de retour | Aucune. |

Exemple :

```text
rknn_lite.release()
```

Remarques d'utilisation :

Call release() après que l'objet RKNNLite n'est plus nécessaire.

Terminer l'inférence du modèle et les opérations de requête connexes avant de libérer l'objet.

### 3.2 Initialisation du chargement et de l'exécution des modèles {#32-model-loading-and-runtime-initialization}

load_rknn

| API | load_rknn |
| --- | --- |
| Fonction | Chargez un modèle RKNN. |
| Paramètres | chemin : Chemin du fichier modèle RKNN. |
|  | key_path: (Facultatif) Chemin du fichier d'enveloppe de clés pour un modèle chiffré. Ce paramètre est requis lors du chargement d'un modèle chiffré RKCE et peut être omis pour un modèle en texte simple. |
| Valeur de retour | Succès: 0; échec: -1. |

Exemple (modèle en texte clair) :

```text
# Load resnet_18.rknn from the current directory.
ret = rknn_lite.load_rknn('./resnet_18.rknn')
```

Exemple (modèle chiffré):

```text
# Load an encrypted model together with its key envelope.
ret = rknn_lite.load_rknn(
    './encrypted_model.rknn',
    key_path='./encrypted_model_key.bin'
)
```

Remarques d'utilisation :

Appelez load_rknn() avant init_runtime() .

Le fichier modèle devrait être un modèle RKNN généré par RKNN Toolkit2.

Description du modèle chiffré :

RKNN Toolkit Lite2 prend en charge le chargement des modèles RKNN chiffrés. Les modèles chiffrés utilisent un schéma de chiffrement hybride (AES-256-CTR + RSA-OAEP): un identifiant RKCE est écrit dans l'en-tête du fichier modèle, le corps du modèle est chiffré avec AES-CTR, et la clé AES est enveloppée par RSA-OAEP dans une enveloppe clé (format RKKE) qui est déployée sur le périphérique avec le modèle chiffré.

Lors du chargement d'un modèle chiffré, passez le fichier clé-enveloppe à travers le paramètre key_path. À Runtime, rknn_init() détecte automatiquement l'identificateur RKCE et effectue le déchiffrement de manière transparente. Après le déchiffrement, le flux d'inférence suivant est le même que pour un modèle en texte simple.

Les modèles chiffrés sont générés sur un PC/serveur à l'aide de l'outil de chiffrement fourni par RKNN Toolkit2 (la clé publique RK rk_public_key.pem est requise). Le chiffrement produit deux fichiers complémentaires :

| Fichier | Descriptif |
| --- | --- |
| xxx.rknn | Modèle RKNN chiffré (identificateur RKCE + corps chiffré AES-CTR) |
| xxx_key.bin | enveloppe clé chiffrée RSA-OAEP (déployée avec le modèle chiffré) |

Les modèles chiffrés sont pris en charge sur les séries RK3562, RK3566, RK3568, RK3576, RK3588, RV1126B, RV1103B et RV1106B.

Remarques :

Le modèle chiffré et son enveloppe de clé doivent être utilisés comme paire correspondante; aucun ne peut être omis.

L'enveloppe de la clé contient les éléments clés nécessaires pour déchiffrer le modèle et devrait être protégée adéquatement contre la divulgation.

Pour plus de détails sur le schéma de chiffrement et l'outil de chiffrement, consultez la section -Code de modèle dans le guide de développement SDK RKNN2.

init_runtime

| API | init_runtime |
| --- | --- |
| Fonction | Initialiser l'environnement Runtime. Cette API doit être appelée avant inférence. |
| Paramètres | cible: plate-forme cible. Par défaut : Aucune. Lorsque vous utilisez le NPU local sur un périphérique cible aarch64, cela reste normalement comme None. |
|  | device_id: ID du périphérique. Par défaut : Aucune. Utilisez ceci seulement lorsque l'environnement d'exécution courant supporte explicitement la sélection des périphériques. |
|  | async_mode : Indique s'il faut activer le mode asynchrone. Par défaut : Faux. |
|  | core_mask: mode de travail NPU Core. Par défaut : RKNNLite.NPU_CORE_AUTO. |
| Valeur de retour | Retourne 0 sur la réussite; retourne -1 si les conditions préalables ne sont pas remplies ou si l'initialisation de l'exécution échoue. |

core_mask peut utiliser les constantes suivantes définies par la classe RKNNLite :

| core_mask | Valeur | Descriptif |
| --- | --- | --- |
| RKNNLite.NPU_CORE_AUTO | 0 | Mode automatique. Valeur par défaut. |
| RKNNLite.NPU_CORE_0 | 1 | Mode 0 de base. |
| RKNNLite.NPU_CORE_1 | 2 | Mode de base 1. |
| RKNNLite.NPU_CORE_2 | 4 | Mode de base 2. |
| RKNNLite.NPU_CORE_0_1 | 3 | Mode combiné Core 0/1. |
| RKNNLite.NPU_CORE_0_1_2 | 7 | Mode combiné Noyau 0/1/2. La description d'interface actuelle marque ceci comme pris en charge uniquement sur RK3588. |
| RKNNLite.NPU_CORE_ALL | 0xffff | Toutes les Noyaux NPU. |

Le code source note que core_mask est valide uniquement pour RK3576 / RK3588.

Exemple :

```text
ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

Remarques d'utilisation :

Appelez load_rknn() en premier. Si aucun modèle n'a été chargé, l'API retourne directement -1.

Si un Runtime existe déjà sur l'objet, l'ancien Runtime est libéré avant la réinitialisation.

L'API retourne -1 si une exception se produit lors de la création d'un Runtime, de la construction de graphiques de modèle, de la configuration du core Mask ou de la vérification de version.

inference() ne peut être appelé qu'après que init_runtime() ait réussi. get_sdk_version() exige également que le temps d'exécution soit initialisé.

{% endraw %}
