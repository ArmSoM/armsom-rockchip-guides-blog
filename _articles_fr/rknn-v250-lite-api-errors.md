---
title: 'RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage'
description: 'RKNN Toolkit Lite2 V2.5.0, partie 5 : vérification des erreurs, Masque de base et logage · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage'
translation_key: rknn-v250-lite-api-errors
slug: rknn-v250-lite-api-errors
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

[RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle](/fr/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, partie 4: API de recherche d'inférence, de périphérique et de version](/fr/articles/rknn-v250-lite-api-inference-queries/)

**RKNN Toolkit Lite2 V2.5.0, partie 5 : vérification des erreurs, Masque de base et logage**

{% raw %}

## 4. Gestion des erreurs {#4-error-handling}

Les API de Lite2 Python de la boîte à outils RKNN rapportent principalement l'état d'exécution par le biais de codes d'état, de valeurs de retour nulles et de journaux d'exécution. Les API retournant l'état doivent être cochées explicitement, et les API de inférence et de requête doivent être cochées pour None avant que leurs résultats ne soient utilisés.

### 4.1 Erreurs de chargement et d'initialisation du modèle {#41-model-loading-and-runtime-initialization-errors}

load_rknn() et init_runtime() utilisent les valeurs de retour suivantes:

Succès: 0

Défaut: -1

Vérifiez immédiatement chaque étape d'initialisation :

```text
ret = rknn_lite.load_rknn('./resnet_18.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

Ne continuer avec inference() ou get_sdk_version() qu'après le chargement du modèle et l'initialisation Runtime.

### 4.2 Vérifications de valeur des entrées et des retours {#42-inference-input-and-return-value-checks}

Avant d'appeler inference() , vérifiez que :

init_runtime() a été complété avec succès;

les entrées sont une liste dont les membres sont les objets ndarray requis par le modèle;

si data_type , data_format , ou inputs_pass_through est utilisé, la valeur correspond à l'entrée réelle;

en mode asynchrone, définir get_frame_id=True si une association de cadre est requise;

Si reuse_outputs=True est activé, les tableaux retournés sont des vues des tampons réutilisables internes et ne doivent pas être conservés entre les appels; copiez-les d'abord si les résultats doivent être conservés.

inference() retourne None si l'exécution n'est pas initialisée, si le paramètre des entrées échoue, si l'exécution du modèle échoue ou si la récupération des sorties échoue. Par conséquent, utilisez une vérification de valeur nulle cohérente:

```text
outputs = rknn_lite.inference(inputs=[input_data])
if outputs is None:
    print('Inference failed')
    exit(-1)
```

### 4.3 Vérifications de la configuration du noyau NPU {#43-npu-core-configuration-checks}

Le code source note que core_mask est valide uniquement pour RK3576 / RK3588. La description de l'interface marque également RKNNLite.NPU_CORE_0_1_2 comme prise en charge uniquement sur RK3588.

Si la sélection manuelle du noyau n'est pas requise, utilisez le RKNNLite par défaut.NPU_CORE_AUTO . Pour une combinaison de puces et de cœurs spécifiques, suivez la validation Runtime. Si la configuration du masque de base échoue, init_runtime() retourne -1 .

### 4.4 Exploitation forestière {#44-logging}

Utilisez le verbe et le verbose_file lors de l'initialisation de RKNNLite pour obtenir des journaux détaillés :

```text
rknn_lite = RKNNLite(
    verbose=True,
    verbose_file='./inference.log'
)
```

Lorsque verbose=True , des journaux détaillés sont imprimés à l'écran. Si verbose_file est également spécifié, les journaux sont aussi écrits dans le fichier spécifié.

Lorsque le chargement du modèle, l'initialisation ou l'inférence de l'exécution échouent, utilisez la valeur de retour de l'API avec les journaux détaillés pour localiser le problème.

## 5. Annexe {#5-appendix}

### 5.1 Documents de référence {#51-reference-documents}

RKNN2 SDK Guide de développement: pile logicielle RKNN2, conversion et quantification de modèles, flux de déploiement et dépannage.

RKNN2 Toolkit Python API Référence : RKNN-Toolkit2 Python API méthodes, paramètres et valeurs de retour.

Documentation RKNN Toolkit2 :

https://github.com/airockchip/rknn-toolkit2/tree/master/doc

Projet RKNN Toolkit2 :

https://github.com/airockchip/rknn-toolkit2

{% endraw %}
