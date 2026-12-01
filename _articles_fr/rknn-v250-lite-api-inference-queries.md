---
title: 'RKNN Toolkit Lite2 V2.5.0, partie 4: API de requête d''inférence, de périphérique et de version'
description: 'RKNN Toolkit Lite2 V2.5.0, partie 4: API de recherche d''inférence, de périphérique et de version · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0, partie 4: API de requête d''inférence, de périphérique et de version'
translation_key: rknn-v250-lite-api-inference-queries
slug: rknn-v250-lite-api-inference-queries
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

**RKNN Toolkit Lite2 V2.5.0, partie 4: API de requête d'inférence, de périphérique et de version**

[RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage](/fr/articles/rknn-v250-lite-api-errors/)

{% raw %}

### 3.3 Inférence du modèle {#33-model-inference}

inférence

| API | inférence |
| --- | --- |
| Fonction | Exécutez l'inférence du modèle sur les entrées spécifiées et retournez les résultats de sortie. |
| Paramètres | Inputs: Données d'entrée. Type: liste; chaque élément est un ndarray. |
|  | data_type: Type de données d'entrée. Par défaut : Aucune. L'interface liste int8, uint8, int16, float16 et float32. |
|  | data_format: Mise en page des données d'entrée. Par défaut : Aucune. Actuellement, il prend en charge "nhwc" et "nchw". |
|  | inputs_pass_through: Passez la liste des drapeaux pour les entrées. Chaque élément utilise 0 / 1 pour indiquer désactivé / activé. Par défaut : Aucune. |
|  | get_frame_id : Pour obtenir l'ID du cadre. Par défaut : Faux. Principalement utilisé en mode asynchrone. |
|  | reuse_outputs : S'il faut réutiliser les tampons de sortie internes. Par défaut : Faux. Lorsque True, l'API retourne les vues des tampons réutilisables internes, adaptés aux boucles d'inférence à long terme; notez que la prochaine inférence écrase les résultats retournés. |
| Valeur de retour | Normalement, renvoie une liste d'objets ndarray de sortie. Si get_frame_id=True, l'ID de la trame est annexé à la fin de la liste. Renvoie Aucune si le temps d'exécution n'est pas initialisé ou si une exception se produit pendant l'inférence. |

Exemple :

```text
outputs = rknn_lite.inference(inputs=[img])
if outputs is None:
    print('Inference failed')
else:
    show_top5(outputs)
```

Pour réduire l'allocation de mémoire dans une boucle d'inférence à long terme, permettre la réutilisation de sortie:

```text
for frame in frames:
    outputs = rknn_lite.inference(
        inputs=[frame],
        reuse_outputs=True
    )
    show_top5(outputs) # consume immediately; results are overwritten
                              # by the next inference
```

Sortie de référence:

```text
-----TOP 5-----
[812]: 0.999442994594574
[404]: 0.0004096269840374589
[657]: 3.284541890025139e-05
[833]: 2.6112385967280716e-05
[895]: 1.8509887013351545e-05
```

Remarques d'utilisation :

init_runtime() doit être complété avec succès avant que cette API ne soit appelée ; sinon, l'API ne renvoie Aucun .

les entrées , data_type , data_format , et inputs_pass_through sont passées à la logique de réglage d'entrée Runtime.

L'API ne renvoie aucune exception si une exception survient lors de la mise en place des entrées, de l'exécution du modèle ou de la récupération des sorties.

Lorsque get_frame_id=False , l'API retourne la liste de sortie normale. Lorsque get_frame_id=True , l'ID de la trame retourné par l'exécution est ajouté à la fin de la liste de sortie.

reuse_outputs par défaut à False , et les tableaux retournés possèdent leur mémoire et restent valides en cas d'appels. Activez reuse_outputs=True uniquement lorsque vous réduisez explicitement l'allocation de mémoire; les tableaux retournés sont alors des vues des tampons réutilisables internes et seront écrasés par la prochaine inférence, alors copiez les résultats d'abord s'ils doivent être conservés.

Après inférence réussi, effectuer le post-traitement requis selon le type de modèle.

### 3.4 Demandes de renseignements concernant les périphériques, les versions et les plateformes {#34-device-version-and-platform-queries}

list_devices

| API | list_devices |
| --- | --- |
| Fonction | Énumérer les appareils actuellement accessibles par ADB et NTB et imprimer les listes des appareils. |
| Paramètres | Aucun |
| Valeur de retour | (adb_devices, ntb_devices): deux objets de liste. Les appareils qui apparaissent également dans la liste NTB sont supprimés de la liste ADB retournée. |

Exemple :

```text
adb_devices, ntb_devices = rknn_lite.list_devices()
```

get_sdk_version

| API | get_sdk_version |
| --- | --- |
| Fonction | Obtenez des informations sur la version SDK. |
| Paramètres | Aucun |
| Valeur de retour | Normalement, renvoie une chaîne sdk_version ; ne renvoie aucune chaîne si l'exécution n'est pas initialisée ou si la requête échoue. |

L'exécution doit être initialisée avec succès avant d'appeler cette API. Comme init_runtime() nécessite un modèle à charger, la séquence standard est load_rknn() → init_runtime() → get_sdk_version() .

Exemple :

```text
sdk_version = rknn_lite.get_sdk_version()
if sdk_version is None:
    print('Get SDK version failed')
```

Renseignements sur la déclaration de référence :

```text
I RKNN: [10:47:23.097] RKNN Runtime Information:
librknnrt version: 1.2.0b1
(a47985372@2021-12-06T10:20:14)

I RKNN: [10:47:23.097] RKNN Driver Information:
version: 0.6.2

I RKNN: [10:47:23.098] RKNN Model Information:
version: 1,
toolkit version: 1.1.2
(compiler version: 1.1.2b13
(1e5726f57@2021-11-29T14:13:55)),
target: RKNPU v2,
target platform: rk3588,
framework name: PyTorch,
framework layout: NCHW
```

list_support_target_platform

| API | list_support_target_platform |
| --- | --- |
| Fonction | Interrogez les plateformes de puces sur lesquelles un modèle RKNN donné peut fonctionner, ou listez les plateformes actuellement supportées. |
| Paramètres | rknn_model: chemin de modèle RKNN. Par défaut : Aucune. Lorsqu'il n'est pas nécessaire, la fonction de requête de plate-forme est appelée directement pour lister les plates-formes actuellement supportées. |
| Valeur de retour | Normalement, il renvoie support_target, un dict. Renvoie None si un chemin de modèle explicitement spécifié n'existe pas. |

Exemple :

```text
support_target = rknn_lite.list_support_target_platform(
    rknn_model='mobilenet_v1.rknn'
)
if support_target is None:
    print('Query target platform failed')
```

Résultat de référence:

```text
**************************************************
Target platforms filled in RKNN model: ['RK3588']
Target platforms supported by this RKNN model: ['RK3588']
**************************************************
```

Remarques d'utilisation :

Lorsque rknn_model=Aucune , la vérification de l'existence de fichier n'est pas effectuée; la fonction de requête de plate-forme sous-jacente est appelée directement.

Lorsqu'un chemin de modèle explicitement spécifié n'existe pas, l'API enregistre une erreur et renvoie Aucune .

{% endraw %}
