---
title: Guide de développement d'applications Rockchip RKADK
description: Guide de développement d'applications Rockchip RKADK — V2.3.2
excerpt: Guide de développement d'applications Rockchip RKADK
translation_key: 193-rockchip-rkadk
slug: 193-rockchip-rkadk
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- ArmSoM
- Rockchip
- RKADK
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement d'applications Rockchip RKADK

Basé sur les sources RKADK V2.3.2 chinois et anglais Rockchip, en conservant les 14 chapitres techniques, API, définitions de type et exemples. Cette référence de plate-forme ArmSoM nécessite de vérifier la carte spécifique, SoC, SDK/BSP, noyau et périphériques; elle n'établit pas de support pour chaque carte ArmSoM. Des exemples proviennent des documents sources. Aucune commande ni aucun test matériel n'ont été exécutés.

La numérotation du chapitre 3 diffère : le chinois a 3.1 Aperçu, 3.2 Référence API et 3.3 Types de données; l'anglais place la vue d'ensemble directement sous le chapitre et les numéros API/types 3.1.3.2. Chaque langue conserve sa numérotation source. Chinois 3.3.6 est intitulé `RKADK_MUXER_MANUAL_SPLIT_ATTR_S`; anglais 3.2.6 dit `RKADK_REC_MANUAL_SPLIT_ATTR_S`. Vérifiez les en-têtes de SDK avant de choisir un type. La déclaration anglaise de `RKADK_RECORD_Single_Stop` rejoint `RKADK_STREAM_TYPE_EenStrmType`; l'orthographe source est conservée et la séparation type/argument doit être vérifiée par rapport au SDK.

Les deux sources sont datées de 2025-08-04. Le typedef de structure fractionnée se termine par `MUXER_MANUAL_SPLIT_ATTR_S`; le dénombrement manuel se termine par `RKADK_MUXER_MANUAL_SPLIT_ATTR_S`, malgré son cap d'énumération. Ces définitions de sources sont conservées et ne doivent pas être traitées comme des en-têtes SDK compilables vérifiés. `RKADK_MUXER_Disbale`, `librokadk.so`, `RGBA9888` et `RV1103/RV1103` dans la liste des plateformes de lecteur sont également des orthographes sources; vérifiez-les par rapport au SDK. Les espaces ont été restaurés sur des lignes de déclaration enveloppées sans modifier les paramètres, les pointeurs ou les identifiants.

| SoC | Linux |
| --- | --- |
| RV1126/RV1109 | 4.19 |
| RV1106/RV1103 | 5.10 |
| RV1103B | 5.10 |
| RK3576 | 6.10 |
| RV1126B | 6.10 |

## 1. Aperçu du système {#1-system-overview}

Rkadk fournit des composants de base et universels tels que l'enregistrement vidéo, la capture de photos, la lecture, la prévisualisation, etc., simplifiant la difficulté de développement d'applications et soutenant le développement rapide des logiciels d'enregistrement audio et vidéo. Ce composant ne prend en charge que la mise en œuvre de la fonctionnalité à un seul processus. Il ne supporte pas plusieurs processus utilisés simultanément, sauf indication contraire.

### 1.1 Présentation de la version {#11-version-introduction}

Version 1.x.x: Autres encapsulations basées sur rkmedia et rockit, correspondant au dépôt maître. Version 2.x.x: Autres encapsulations basées sur rockit, correspondant au dépôt de développement.

## 2. Enregistrement {#2-record}

### 2.1 Aperçu {#21-overview}

Fonctions d'enregistrement vidéo de base, offrant les fonctionnalités suivantes au produit : Création et destruction des tâches d'enregistrement Démarrer et arrêter les tâches d'enregistrement Coupe manuelle des fichiers d'enregistrement Enregistrement en différé Enregistrement en pré-enregistrement Image-In-Picture (PiP) Les tâches d'enregistrement obtiennent des informations vidéo et audio via le module de paramètres, démarrent et arrêtent VENC (encodage vidéo), démarrent et arrêtent AENC (encodage audio), et appellent le module Muxer pour créer des fichiers d'enregistrement et écrire des images dans les fichiers. Chaque tâche d'enregistrement correspond à un ou plusieurs fichiers d'enregistrement. Chaque fichier doit correspondre à un canal d'encodage vidéo et, si un enregistrement audio est nécessaire, un canal d'encodage audio doit être ajouté. Plusieurs fichiers d'enregistrement dans le même type de tâche d'enregistrement ont le même type d'enregistrement, les mêmes conditions de slice, et en mode enregistrement time-lapse, ils ont également le même intervalle time-lapse. Différents temps d'enregistrement peuvent être configurés.

Post AI ISP: RV1106/RV1126/RV1109 puce prend en charge la réduction du bruit dans les environnements de lumière dim et le traitement intelligent de l'amélioration des images de sortie VI via AI ISP, qui peut encore présenter une image plus claire sans glisser les ombres, le bruit faible, et même dans les environnements de lumière dim.

### 2.2 Référence API {#22-api-reference}

#### 2.2.1 RKADK_RECORD_Create {#221-rkadk_record_create}

**Description**

Créer une tâche d'enregistrement vidéo.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Create(RKADK_RECORD_ATTR_S *pstRecAttr, RKADK_MW_PTR *ppRecorder);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstRecAttr | Attributs d'enregistrement des tâches | Entrée |
| ppRecorder | Création d'un pointeur de tâche d'enregistrement | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

Chaque tâche d'enregistrement prend en charge un maximum de 2 fichiers d'enregistrement simultanément. Chaque fichier d'enregistrement doit avoir au moins 1 flux vidéo et prend en charge l'encapsulation d'un flux vidéo et d'un flux audio simultanément au plus. Elle ne soutient pas la création de la même tâche à plusieurs reprises. Après avoir créé une tâche d'enregistrement, RKADK_RECORD_Start doit être appelé pour commencer l'enregistrement. Pour activer la fonction Image-in-Picture, elle doit être activée par stPipAttr lorsque RKADK_RECORD_Create, qui créera ensuite la voie Image-in-Picture.

**Exemple**

rkadk_record_test.

**Voir aussi**

RKADK_RECORD_Destroy.

#### 2.2.2 RKADK_RECORD_Destroy {#222-rkadk_record_destroy}

**Description**

Détruisez les tâches vidéo.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Destroy(RKADK_MW_PTR pRecorder);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RECORD_Destroy ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Seules les tâches d'enregistrement créées peuvent être détruites, et la destruction répétée de la même tâche d'enregistrement n'est pas prise en charge.

**Exemple**

rkadk_record_test.

**Voir aussi**

RKADK_RECORD_Create

#### 2.2.3 RKADK_RECORD_Start {#223-rkadk_record_start}

**Description**

Démarrer l'enregistrement des tâches.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Start(RKADK_MW_PTR pRecorder);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RECORD_Start ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Il est possible de redémarrer une tâche d'enregistrement après l'avoir arrêtée.

**Exemple**

rkadk_record_test.

**Voir aussi**

RKADK_RECORD_Stop

#### 2.2.4 RKADK_RECORD_Stop {#224-rkadk_record_stop}

**Description**

Arrête d'enregistrer les tâches.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Stop(RKADK_MW_PTR pRecorder);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RECORD_Stop ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Arrêt répété de la même tâche d'enregistrement n'est pas supporté.

**Exemple**

rkadk_record_test.

**Voir aussi**

RKADK_RECORD_Start

#### 2.2.5 RKADK_RECORD_Single_Start {#225-rkadk_record_single_start}

**Description**

Démarrer la tâche d'enregistrement pour un flux spécifié.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Single_Start(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| enStrmType | Type de flux | Entrée |

**Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Notes**

L'interface RKADK_RECORD_Single_Start ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Utilisé en conjonction avec RKADK_RECORD_Single_Stop. Prend en charge le redémarrage de la tâche d'enregistrement après l'arrêt.

**Exemple**

rkadk_record_test.

** Sujets connexes**

RKADK_RECORD_Single_Stop.

#### 2.2.6 RKADK_RECORD_Single_Stop {#226-rkadk_record_single_stop}

**Description**

Arrêtez la tâche d'enregistrement pour un flux spécifié.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Single_Stop(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_EenStrmType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| enStrmType | Type de flux | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Notes**

L'interface RKADK_RECORD_Stop ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Utiliser en combinaison avec RKADK_RECORD_Single_Start. Ne supporte pas l'arrêt de la même tâche d'enregistrement à plusieurs reprises.

**Exemple**

rkadk_record_test.

** Sujets connexes**

RKADK_RECORD_Single_Start

#### 2.2.7 RKADK_RECORD_Reset {#227-rkadk_record_reset}

**Description**

Reconfigurer la tâche d'enregistrement.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_Reset(RKADK_MW_PTR *ppRecorder);
```

**paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| ppRecorder | Pointeur pour enregistrer la tâche | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RECORD_Reset ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Lors du changement de résolution, de fréquence d'image, de débit binaire, de type encodage ou d'enregistrement, réinitialisez les paramètres du module Record dans le fichier ini en utilisant l'API RKADK_PARAM_SetCamParam. RV1126/RV1109 et RK3576 ne prennent pas en charge le changement dynamique de résolution et le type d'encodage. Toi

besoin de RKADK_RECORD_Destroy d'abord, puis configurer la nouvelle résolution ou le type d'encodage, et enfin RKADK_RECORD_Create à nouveau. Si Record et d'autres modules partagent le canal VI, la résolution des modules Record et multiplexing doit être commutée simultanément pour éviter les erreurs de résolution VI et VENC.

**Exemple**

rkadk_record_test.

**Voir aussi**

Aucun

#### 2.2.8 RKADK_RECORD_ManualSplit {#228-rkadk_record_manualsplit}

**Description**

Séparer manuellement les fichiers vidéo.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_ManualSplit(RKADK_MW_PTR pRecorder, RKADK_REC_MANUAL_SPLIT_ATTR_S *pstSplitAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| pstSplitAttr | Paramètres manuels d'attributs fractionnés | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RECORD_ManualSplit ne peut être utilisée qu'après la création d'une tâche d'enregistrement. Prend en charge la division manuelle répétée des fichiers vidéo lorsque la division manuelle des fichiers vidéo n'a pas pris fin.

**Exemple**

rkadk_record_test.

**Voir aussi**

Non

#### 2.2.9 RKADK_RECORD_GetAencChn {#229-rkadk_record_getaencchn}

**Description**

Obtenez la vidéo AENC channel ID.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_GetAencChn();
```

** Valeur de retour**

ID de canal AENC utilisé pour l'enregistrement.

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

#### 2.2.10 RKADK_GetThmInMp4 {#2210-rkadk_getthminmp4}

**Description**

Obtenez les données miniatures des fichiers MP4.

**Syntaxe**

```c
RKADK_S32 RKADK_GetThmInMp4(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_U8 *pu8Buf, RKADK_U32 *pu32Size);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pszFileName | Chemin de fichier MP4 | Entrée |
| pu8Buf | Entrée : pointeur de stockage des données miniatures, sortie : données miniatures réelles | Entrée/sortie |
| taille | Entrée : longueur pu8Buf, sortie : longueur réelle des données miniatures | Entrée/sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_thumb.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

Aucun

#### 2.2.11 RKADK_GetThmInMp4Ex {#2211-rkadk_getthminmp4ex}

**Description**

MP4 obtient l'interface d'extension de vignettes, obtient les données de vignettes à partir des fichiers MP4 et prend en charge la spécification du type et de la résolution des vignettes de sortie. Il doit être utilisé avec RKADK_ThmBufFree.

**Syntaxe**

```c
RKADK_S32 RKADK_GetThmInMp4Ex(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pszFileName | Chemin de fichier MP4 | Entrée |
| pstThumbAttr | Pointeur de structure de l'attribut Thumbnail | Entrée/sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_thumb.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

RKADK_ThmBufFree

#### 2.2.12 RKADK_ThmBufFree {#2212-rkadk_thmbuffree}

**Description**

Relâchez la mémoire demandée par RKADK_GetThmInMp4Ex. Il doit être utilisé avec RKADK_GetThmInMp4Ex.

**Syntaxe**

```c
RKADK_S32 RKADK_ThmBufFree(RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstThumbAttr | Pointeur de structure de l'attribut Thumbnail | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_thumb.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

RKADK_GetThmInMp4Ex

#### 2.2.13 RKADK_RECORD_SetRotation {#2213-rkadk_record_setrotation}

**Description**

Réglez la rotation des enregistrements.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_SetRotation(RKADK_MW_PTR pRecorder, ROTATION_E enRotation, RKADK_STREAM_TYPE_E enStreamType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| enRotation | Angle de rotation | Entrée |
| enStreamType | Type de flux | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_record_test

#### 2.2.14 RKADK_RECORD_ToggleMirror {#2214-rkadk_record_togglemirror}

**Description**

Réglez le miroir d'enregistrement.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_ToggleMirror(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType, bool mirror);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| enStreamType | Type de flux | Entrée |
| miroir | Indique s'il faut activer le miroir | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

#### 2.2.15 RKADK_RECORD_ToggleFlip {#2215-rkadk_record_toggleflip}

**Description**

Définissez le Flip d'enregistrement.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_ToggleFlip(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType, bool flip);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| enStreamType | Type de flux | Entrée |
| Flip | Indique s'il faut activer flip | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

#### 2.2.16 RKADK_RECORD_FileCacheInit {#2216-rkadk_record_filecacheinit}

**Description**

L'initialisation de File Cache vise à rendre l'écriture de fichier plus lisse. Activer File Cache signifie que les fichiers sont écrits sur le périphérique de stockage par DirectIO, et le mécanisme cache du noyau n'est pas efficace.

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_FileCacheInit(FILE_CACHE_ARG *pstFileCacheAttr)
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstFileCacheAttr | Pointeur d'attribut de fichier Cache | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

File Cache n'est pas activé par défaut. Pour activer File Cache, la variable d'environnement file_cache_env doit être définie

```text
export file_cache_env=1
```

Si File Cache est activé, cette interface doit être appelée avant RKADK_RECORD_Create, et il ne faut l'appeler qu'une seule fois, sinon il n'est pas nécessaire de l'appeler. Activer File Cache aura besoin de mémoire supplémentaire, et la taille de la mémoire est déterminée par u32TotalCache. Cette interface doit être utilisée en paire avec RKADK_RECORD_FileCacheDeInit

**Exemple**

rkadk_record_test

#### 2.2.17 RKADK_RECORD_FileCacheDeInit {#2217-rkadk_record_filecachedeinit}

**Description**

Cache de fichier de désinitialisation

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_FileCacheDeInit();
```

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Avis**

Il doit être utilisé avec RKADK_RECORD_FileCacheInit. Si File Cache est activé, cette interface doit être appelée après RKADK_RECORD_Destroy, sinon il n'est pas nécessaire de l'appeler. rkadk_record_test

#### 2.2.18 RKADK_RECORD_FileCacheSetMode {#2218-rkadk_record_filecachesetmode}

**Description**

Définir le type d'enregistrement pour File Cache.

**Syntaxe**

```c
void RKADK_RECORD_FileCacheSetMode(RKADK_REC_TYPE_E enRecType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| enRecType | Type d'enregistrement | Entrée |

**Exigences**

En-tête : rkadk_record.h Fichier bibliothèque : librkadk.so

**Notes**

Après avoir activé File Cache, lors du changement de type d'enregistrement, cette API doit être appelée pour définir un nouveau type d'enregistrement pour File Cache. rkadk_aov_record_test

#### 2.2.19 RKADK_MEDIA_EnablePostIsp {#2219-rkadk_media_enablepostisp}

**Description**

Activer le ISP de poste, en plus de l'interface, vous pouvez également activer le ISP de poste en configurant post_aiisp dans le capteur ini.

**Syntaxe**

```c
RKADK_S32 RKADK_MEDIA_EnablePostIsp(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_POST_ISP_ATTR_S *pstPostIspAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux | Entrée |
| pstPostIspAttr | Afficher le pointeur d'attributs du ISP | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_media_comm.h Fichier bibliothèque : librkadk.so

#### 2.2.20 RKADK_MEDIA_SetPostIspAttr {#2220-rkadk_media_setpostispattr}

**Description**

Régler dynamiquement les attributs de l'AIP.

**Syntaxe**

```c
RKADK_S32 RKADK_MEDIA_SetPostIspAttr(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool bEnable, RKADK_POST_ISP_ATTR_S *pstPostIspAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux | Entrée |
| bEnable | Interrupteur de fonction de ISP, attribut dynamique | Entrée |
| pstPostIspAttr | Afficher le pointeur d'attributs du ISP | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_media_comm.h Fichier bibliothèque : librkadk.so

#### 2.2.21 RKADK_RECORD_SetPipAttr {#2221-rkadk_record_setpipattr}

**Description**

Définir dynamiquement les attributs image-in-image (PiP).

**Syntaxe**

```c
RKADK_S32 RKADK_RECORD_SetPipAttr(RKADK_MW_PTR pRecorder, RKADK_PIP_ATTR_S *pstPipAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche | Entrée |
| pstPipAttr | Attributs image-in-image | Entrée |

**Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_record.h

Fichier de bibliothèque : librkadk.so Note Pour activer la fonction Image-in-Picture, il doit être activé par stPipAttr lorsque RKADK_RECORD_Create, qui créera ensuite le chemin Image-in-Picture.

### 2.3 Type de données {#23-type-of-data}

Le module d'enregistrement vidéo fournit principalement les types de données suivants : RKADK_MW_PTR : Pointeur pour enregistrer la tâche RECORD_FILE_NUM_MAX : Le nombre maximum de fichiers enregistrés simultanément par une seule tâche d'enregistrement RKADK_REC_EVENT_CALLBACK_FN : Pointeur de fonction de rappel d'événements RKADK_REC_TYPE_E : Énumération de type d'enregistrement RKADK_REC_REQUEST_FILE_NAMES_FN : Demande de pointeur de fonction de nom de fichier vidéo RKADK_REC_PTS_CALLBACK_FN : Pointeur de fonction de rappel d'horodatage d'images vidéo RKADK_RECORD_ATTR_S: Structure d'attribut de tâche d'enregistrement RKADK_REC_MANUAL_SPLIT_ATTR_S: Structure d'attribut de division manuelle FILE_CACHE_ARG: Structure d'attribut de cache de fichier RKADK_POST_ISP_ATTR_S: Structure d'attribut de poste AI ISP RKADK_MOUNT_SDCARD_FN: Pointeur de fonction de montage de carte SD RKADK_AOV_ATTR_S: Structure d'attribut d'AOV RKADK_PIP_ATTR_S: Structure d'attribut d'image en image

#### 2.3.1 Types de données publiques {#231-public-data-types}

**Description**

Définition des types de données de base.

**Définition**

```text
typedef unsigned char RKADK_U8;
typedef unsigned short RKADK_U16;
typedef unsigned int RKADK_U32;

typedef signed char RKADK_S8;
typedef short RKADK_S16;
typedef int RKADK_S32;

typedef unsigned long RKADK_UL;
typedef signed long RKADK_SL;
typedef float RKADK_FLOAT;
typedef double RKADK_DOUBLE;

#ifndef _M_IX86
typedef unsigned long long RKADK_U64;
typedef long long RKADK_S64;
#else
typedef unsigned __int64 RKADK_U64;
typedef __int64 RKADK_S64;
#endif

typedef char RKADK_CHAR;
#define RKADK_VOID void

typedef unsigned int RKADK_HANDLE;

typedef RKADK_VOID *RKADK_MW_PTR;

typedef char (*ARRAY_FILE_NAME)[RKADK_MAX_FILE_PATH_LEN];

typedef enum {
  RKADK_FALSE = 0,
  RKADK_TRUE = 1,
} RKADK_BOOL;

#ifndef NULL
#define NULL 0L
#endif

#define RKADK_NULL 0L
#define RKADK_SUCCESS 0
#define RKADK_FAILURE (-1)
```

#### 2.3.2 RKADK_MW_PTR {#232-rkadk_mw_ptr}

**Description**

Définir le pointeur de tâche

**Définition**

```text
typedef RKADK_VOID *RKADK_MW_PTR;
```

#### 2.3.3 RKADK_MAX_SENSOR_CNT {#233-rkadk_max_sensor_cnt}

**Description**

Définir le nombre maximal de capteurs supportés, qui peuvent être ajustés en fonction de la situation réelle

**Définition**

```text
#define RKADK_MAX_SENSOR_CNT 8
```

#### 2.3.4 RECORD_FILE_NUM_MAX {#234-record_file_num_max}

**Description**

Définir le nombre maximal de fichiers enregistrés simultanément par une seule tâche d'enregistrement.

**Définition**

```text
#define RECORD_FILE_NUM_MAX 2
```

#### 2.3.5 RKADK_REC_EVENT_CALLBACK_FN {#235-rkadk_rec_event_callback_fn}

**Description**

Définir le pointeur de la fonction callback de l'événement vidéo.

**Définition**

```text
typedef RKADK_MUXER_EVENT_CALLBACK_FN RKADK_REC_EVENT_CALLBACK_FN;
```

**Types de données et interfaces connexes**

RKADK_MUXER_EVENT_CALLBACK_FN

#### 2.3.6 RKADK_REC_TYPE_E {#236-rkadk_rec_type_e}

**Description**

Définir le dénombrement des types d'enregistrement.

**Définition**

```text
typedef RKADK_MUXER_REC_TYPE_E RKADK_REC_TYPE_E;
```

**Types de données et interfaces connexes**

RKADK_MUXER_REC_TYPE_E

#### 2.3.7 RKADK_REC_REQUEST_FILE_NAMES_FN {#237-rkadk_rec_request_file_names_fn}

**Description**

Définissez le pointeur de fonction callback pour demander le nom du fichier vidéo.

**Définition**

```text
typedef RKADK_S32 (*RKADK_REC_REQUEST_FILE_NAMES_FN)(RKADK_MW_PTR pRecorder, RKADK_U32
u32FileCnt, RKADK_CHAR(*paszFilename)[RKADK_MAX_FILE_PATH_LEN]);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pRecorder | Pointeur pour enregistrer la tâche |
| u32FileCnt | Nombre de noms de fichiers demandés |
| paszFilename | Enregistrer le nom du fichier tampon |

**Types de données et interfaces connexes**

RKADK_MW_PTR RKADK_RECORD_ATTR_S

#### 2.3.8 RKADK_REC_PTS_CALLBACK_FN {#238-rkadk_rec_pts_callback_fn}

**Description**

Définir le pointeur de la fonction callback de l'image vidéo.

**Définition**

```text
typedef RKADK_MUXER_PTS_CALLBACK_FN RKADK_REC_PTS_CALLBACK_FN;
```

**Types de données et interfaces connexes**

RKADK_MUXER_PTS_CALLBACK_FN RKADK_RECORD_ATTR_S

#### 2.3.9 RKADK_MOUNT_SDCARD_FN {#239-rkadk_mount_sdcard_fn}

**Description**

Définir le pointeur de la fonction de montage de la carte SD.

**Définition**

```text
typedef int (*RKADK_MOUNT_SDCARD_FN)(void);
```

**Types de données et interfaces connexes**

RKADK_RECORD_ATTR_S

#### 2.3.10 RKADK_RECORD_ATTR_S {#2310-rkadk_record_attr_s}

**Description**

Définir la structure de l'attribut d'enregistrement des tâches.

**Définition**

```text
typedef struct {
  RKADK_S32 s32CamID;                                  /* Camera ID */
  RKADK_U32 u32FragKeyFrame;
  RKADK_REC_REQUEST_FILE_NAMES_FN pfnRequestFileNames; /* rec callbak */
  RKADK_REC_EVENT_CALLBACK_FN pfnEventCallback;        /* event callbak */
  RKADK_AOV_ATTR_S stAovAttr;
  RKADK_POST_ISP_ATTR_S *pstPostIspAttr;
  RKADK_MOUMNT_SDCARD_FN pfnMountSdcard;
  RKADK_PIP_ATTR_S stPipAttr[RECORD_FILE_NUM_MAX];
  RKADK_U32 u32GetThumbTime[RECORD_FILE_NUM_MAX];      /* get thumbnail delay time(ms) when
enbale file cache, default: 3000(ms) */
  RKADK_THIRD_MUXER_ATTR_S *pstThirdMuxerAttr;         /* third party muxer attr */
} RKADK_RECORD_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| s32CamID | ID de la caméra |
| u32FragKeyFrame | Indique si le fichier vidéo est découpé en images I |
| pfnRequestFileNames | Demander le pointeur de la fonction nom du fichier |
| pfnEventCallback | Enregistrer le pointeur de la fonction callback événement |
| stAovAttr | Attributs AOV (toujours sur vidéo) |
| pstPostIspAttr | Post AI attributs de ISP |
| pfnMountSdcard | Pointeur de fonction de montage Sdcard |
| stPipAttr | Attributs image-in-image |
| u32GetThumbTime | Obtenir le délai de retard de vignettes (ms) lorsque le cache de fichier enbale |
| pstThirdMuxerAttr | Pointeur d'attribut tiers Muxer |

**Types de données et interfaces connexes**

RKADK_REC_EVENT_CALLBACK_FN RKADK_REC_REQUEST_FILE_NAMES_FN RKADK_MOUMNT_SDCARD_FN RKADK_AOV_ATTR_S RKADK_POST_ISP_ATTR_S RKADK_PIP_ATTR_S RKADK_THIRD_MUXER_ATTR_S RKADK_RECORD_Create

#### 2.3.11 RKADK_REC_MANUAL_SPLIT_ATTR_S {#2311-rkadk_rec_manual_split_attr_s}

**Description**

Définir la structure des attributs fractionnés manuellement.

**Définition**

```text
typedef MUXER_MANUAL_SPLIT_ATTR_S RKADK_REC_MANUAL_SPLIT_ATTR_S;
```

**Types de données et interfaces connexes**

MUXER_MANUAL_SPLIT_ATTR_S RKADK_RECORD_ManualSplit

#### 2.3.12 FILE_CACHE_ARG {#2312-file_cache_arg}

**Description**

Définir la structure de l'attribut File Cache.

**Définition**

```text
typedef struct _FILE_CACHE_ARG {
  const char *sdcard_path;
  int write_cache;  /* write cache size(byte), default 1M */
  int total_cache;  /* total cache size(byte), default 10M */
  FILE_WRITE_THREAD_ARG write_thread_arg;
  FILE_SDCARD_ARG sdcard_arg;
} FILE_CACHE_ARG;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| sdcard_path | Chemin de montage de la carte SD |
| write_cache | Taille de cache pour chaque fichier d'écriture |
| total_cache | Taille totale de la cache |
| write_thread_arg | Écrire l'attribut thread |
| sdcard_arg | attribut sdcard |

**Types de données et interfaces connexes**

RKADK_RECORD_FileCacheInit FILE_WRITE_THREAD_ARG FILE_SDCARD_ARG

#### 2.3.13 FILE_WRITE_THREAD_ARG {#2313-file_write_thread_arg}

**Description**

Définir la structure des attributs du thread d'écriture.

**Définition**

```text
typedef enum _FILE_SCHED_POLICY {
  FILE_SCHED_OTHER = 0,
  FILE_SCHED_BATCH,
  FILE_SCHED_IDLE,
  FILE_SCHED_FIFO,      /* sched_priority[1, 99] */
  FILE_SCHED_RR,        /* sched_priority[1, 99] */
} FILE_SCHED_POLICY;

typedef struct _FILE_WRITE_THREAD_ARG {
  FILE_SCHED_POLICY sched_policy;
  int priority; /* SCHED_OTHER/SCHED_IDLE/SCHED_BATCH inoperative */
} FILE_WRITE_THREAD_ARG;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| sched_policy | Politique relative au calendrier des fils |
| Priorité | Priorité des fils |

**Types de données et interfaces connexes**

RKADK_RECORD_FileCacheInit

FILE_CACHE_ARG

#### 2.3.14 FILE_SDCARD_ARG {#2314-file_sdcard_arg}

**Description**

Définir la structure de l'attribut sdcard.

**Définition**

```text
typedef struct _FILE_SDCARD_ARG {
    FILE_CACHE_SDCARD_LOCK lock;
    FILE_CACHE_SDCARD_UNLOCK unlock;
    FILE_CACHE_MOUMNT_SDCARD mount_sdcard;
    FILE_CACHE_UMOUMNT_SDCARD umount_sdcard;
} FILE_SDCARD_ARG;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| verrou | fonction de verrouillage de l'opération sdcard |
| déverrouillage | fonction de déverrouillage de l'opération sdcard |
| mount_sdcard | fonction de montage sdcard |
| umount_sdcard | sdcard fonction de démontage |

**Types de données et interfaces connexes**

FILE_CACHE_ARG

#### 2.3.15 RKADK_POST_ISP_ATTR_S {#2315-rkadk_post_isp_attr_s}

**Description**

Définir la structure d'attributs de ISP de poste.

**Définition**

```text
typedef struct {
  AIISP_CALLBACK_FUNC_S stAiIspCallback;      /* post isp callback function */
  const RK_CHAR        *pModelFilePath;       /* post isp model file path   */
  RK_U32                u32FrameBufCnt;       /* RW; frame buffer cnt    */
} RKADK_POST_ISP_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| stAiIspCallback | Fonction de mise à jour du paramètre NR de l'IA callback |
| pModelFilePath | Poster le chemin de fichier du modèle de ISP |
| u32FrameBufCnt | tampon de cadre cnt, par défaut 1 |

**Types de données et interfaces connexes**

RKADK_MEDIA_EnablePostIsp RKADK_MEDIA_SetPostIspAttr

#### 2.3.16 RKADK_AOV_ATTR_S {#2316-rkadk_aov_attr_s}

**Description**

Définir la structure des attributs AOV.

**Définition**

```text
typedef struct {
  RKADK_ISP_WAKE_UP_PAUSE_FN pfnSingleFrame;
  RKADK_ISP_WAKE_UP_RESUME_FN pfnMultiFrame;
} RKADK_AOV_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pfnSingleFrame | Pointeur vers la fonction de mode mono-image |
| pfnMultiFrame | Pointeur vers la fonction multi-frame mode |

**Types de données et interfaces connexes**

RKADK_RECORD_Create

#### 2.3.17 RKADK_PIP_ATTR_S {#2317-rkadk_pip_attr_s}

**Description**

Définir la structure pour les attributs image-in-image.

**Définition**

```text
typedef struct {
  RKADK_BOOL bEnablePip;                      /* enable picture-in-picture */
  RKADK_U32 u32AvsGrpId;                      /* AVS group id [0, AVS_MAX_GRP_NUM)] */
  RKADK_U32 u32AvsBufCnt;                     /* default 2, min value 2 */
  RKADK_U32 u32SubCamId;                      /* subwindow camera id */
  RKADK_STREAM_TYPE_E enSubStreamType;        /* subwindow stream type */
  RKADK_RECT_S stSubRect;                     /* The subwindow is based on the display area
of the main window */
} RKADK_PIP_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bEnablePip | Activer l'image dans l'image |
| u32AvsGrpId | AVS Group Id utilisé pour l'image en image |
| u32AvsBufCnt | Nombre maximal de tampons d'image cibles pour AVS |
| u32Sous-CamId | Id de caméra sous-fenêtre |
| enSubStreamType | Type de flux de sous-fenêtre |
| stSubRect | Zone d'affichage de la sous-fenêtre dans la fenêtre principale |

**Types de données et interfaces connexes**

RKADK_RECORD_Create RKADK_RECORD_SetPipAttr

## 3. Muxer {#3-muxer}

Cette section fournit des fonctionnalités de base de muxer, offrant les caractéristiques suivantes à la couche de produit: Création et destruction de muxer. Début et arrêt de muxer. Découpage manuel des fichiers Chaque muxer prend en charge l'emballage simultané de deux fichiers au maximum. Chaque fichier Muxer comprend au moins un flux vidéo, avec un support maximum d'emballage d'un flux vidéo et d'un flux audio simultanément. Plusieurs muxer peuvent être créés en même temps. Prend en charge les emballages de flux tiers.

### 3.1 Référence de l'API {#31-api-reference}

#### 3.1.1 RKADK_MUXER_Create {#311-rkadk_muxer_create}

**Description**

Créer un muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Create(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstMuxerAttr | Attributs Muxer | Entrée |
| ppHandle | Pointeur pour créer muxer | Sortie |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Créer le même muxer à plusieurs reprises n'est pas supporté. Après avoir créé le muxer, vous devez appeler RKADK_MUXER_Enable pour activer le muxer, puis appeler RKADK_MUXER_Start pour démarrer le muxer.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Destroy.

#### 3.1.2 RKADK_MUXER_Destroy {#312-rkadk_muxer_destroy}

**Description**

Détruisez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Destroy(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Seuls les muxers créés peuvent être détruits; la destruction répétée du même muxer n'est pas supportée. Avant de détruire le muxer, vous devez d'abord appeler RKADK_MUXER_Stop pour arrêter le muxer, puis appeler RKADK_MUXER_Disable pour désactiver le muxer.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Create

#### 3.1.3 RKADK_MUXER_Enable {#313-rkadk_muxer_enable}

**Description**

Activez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Enable(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstMuxerAttr | Attributs Muxer | Entrée |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Utiliser en conjonction avec RKADK_MUXER_Disable.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Disable.

#### 3.1.4 RKADK_MUXER_Disable {#314-rkadk_muxer_disable}

**Description**

Désactivez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Disable(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Utilisé en conjonction avec RKADK_MUXER_Enable.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Enable

#### 3.1.5 RKADK_MUXER_Start {#315-rkadk_muxer_start}

**Description**

Initialisez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Start(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Muxer peut être redémarré après avoir été arrêté.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Stop

#### 3.1.6 RKADK_MUXER_Stop {#316-rkadk_muxer_stop}

**Description**

Arrêtez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Stop(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

L'arrêt répété du même muxer n'est pas supporté.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Start

#### 3.1.7 RKADK_MUXER_Single_Start {#317-rkadk_muxer_single_start}

**Description**

Démarre le muxer du flux spécifié.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Single_Start(RKADK_MW_PTR pHandle, int s32MuxerId, int s32VencChn);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur encapsulateur | Entrée |
| S32MuxerId | Idées de Muxer | Entrée |
| S32VencChn | canal Venc; si c'est un muxer de flux tiers, s32VencChn doit être réglé sur -1 | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Utilisé en conjonction avec RKADK_MUXER_Single_Stop. Prend en charge le redémarrage du muxer après qu'il ait été arrêté.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Single_Stop

#### 3.1.8 RKADK_MUXER_Single_Stop {#318-rkadk_muxer_single_stop}

**Description**

Arrêtez le muxer du flux spécifié.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Single_Stop(RKADK_MW_PTR pHandle, int s32MuxerId, int s32VencChn);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de l'emballeur | Entrée |
| S32MuxerId | Idées de Muxer | Entrée |
| S32VencChn | canal Venc, s'il s'agit d'un emballage de flux tiers, s32VencChn doit être réglé sur -1 | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Utiliser en conjonction avec RKADK_MUXER_Single_Start. Ne supporte pas l'arrêt du même muxer à plusieurs reprises.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Single_Start

#### 3.1.9 RKADK_MUXER_ManualSplit {#319-rkadk_muxer_manualsplit}

**Description**

Séparer manuellement les fichiers.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_ManualSplit(RKADK_MW_PTR pHandle, RKADK_MUXER_MANUAL_SPLIT_ATTR_S *pstSplitAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pRecorder | Pointeur de la taille | Entrée |
| pstSplitAttr | Paramètres manuels d'attributs fractionnés | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Prend en charge plusieurs fois manuellement les fichiers avant que la division manuelle soit terminée.

**Exemple**

rkadk_muxer_test

#### 3.1.10 RKADK_MUXER_Reset {#3110-rkadk_muxer_reset}

**Description**

Réinitialisez le muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_Reset(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librokadk.so

**Notes**

Avant d'appeler RKADK_MUXER_Reset, appelez d'abord RKADK_MUXER_SetResetState pour définir le muxer pour réinitialiser l'état; après RKADK_MUXER_Reset, vous devez appeler RKADK_MUXER_ResetParam pour reconfigurer les paramètres de muxer; après RKADK_MUXER_ResetParam, appelez de nouveau RKADK_MUXER_SetResetState pour définir le muxer dans un état non-reset.

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_ResetParam RKADK_MUXER_SetResetState

#### 3.1.11 RKADK_MUXER_ResetParam {#3111-rkadk_muxer_resetparam}

**Description**

Reconfigurer les paramètres de muxer.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_ResetParam(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstMuxerAttr | Attributs Muxer | Entrée |
| pHandle | Pointeur de la taille | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Reset RKADK_MUXER_SetResetState

#### 3.1.12 RKADK_MUXER_SetResetState {#3112-rkadk_muxer_setresetstate}

**Description**

Réglez l'état de réinitialisation du muxer.

**Syntaxe**

```c
void RKADK_MUXER_SetResetState(RKADK_MW_PTR pHandle, bool state);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Pointeur de la taille | Entrée |
| État | Indique s'il faut réinitialiser, définir à True avant de réinitialiser et Faux après réinitialiser | Entrée |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_muxer_test.

** Sujets connexes**

RKADK_MUXER_Reset RKADK_MUXER_ResetParam

#### 3.1.13 RKADK_MUXER_BuildInThumb {#3113-rkadk_muxer_buildinthumb}

**Description**

Configurez des vignettes dans des fichiers.

**Syntaxe**

```c
RKADK_S32 RKADK_MUXER_BuildInThumb(RKADK_MW_PTR pHandle, RKADK_MUXER_THUMB_INFO_S stThumbInfo);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Encodeur pointeur | Entrée |
| stThumbInfo | Renseignements sur les vignettes | Entrée |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Notes**

Si vous devez intégrer des vignettes dans des fichiers, RKADK_MUXER_Create doit être configuré correctement avec une résolution de vignette pour réserver de l'espace pour le stockage des vignettes. Seuls les fichiers MP4 prennent en charge les vignettes de compilation.

**Exemple**

rkadk_muxer_test.

#### 3.1.14 RKADK_MUXER_WriteVideoFrame {#3114-rkadk_muxer_writevideoframe}

**Description**

Écrire des données de flux vidéo.

**Syntaxe**

```c
int RKADK_MUXER_WriteVideoFrame(RKADK_MUXER_DATA_S stData, void *handle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignée | Pointeur de la taille | Entrée |
| stData | Données du flux vidéo | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_muxer_test.

#### 3.1.15 RKADK_MUXER_WriteAudioFrame {#3115-rkadk_muxer_writeaudioframe}

**Description**

Écrire des données de flux audio.

**Syntaxe**

```c
int RKADK_MUXER_WriteAudioFrame(RKADK_MUXER_DATA_S stData, void *handle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignée | Pointeur de la taille | Entrée |
| stData | Données du flux audio | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_muxer.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_muxer_test.

### 3.2 Types de données {#32-data-types}

Le module Muxer fournit principalement les types de données suivants : RKADK_MUXER_FILE_TYPE_E : Types de fichiers Muxer RKADK_MUXER_EVENT_E : Types d'événements Muxer RKADK_MUXER_FILE_EVENT_INFO_S : Structure pour les informations relatives aux événements liés aux fichiers RKADK_MUXER_EVENT_INFO_S : Structure pour les informations relatives aux événements muxer RKADK_MUXER_EVENT_CALLBACK_FN : Fonction de rappel pointeur vers l'événement RKADK_MUXER_MANUAL_SPLIT_ATTR_S : Structure pour les attributs de fraction manuelle RKADK_MUXER_MANUAL_SPLIT_TYPE_E : dénombrement fractionné manuellement types RKADK_MUXER_ATTR_S: Structure pour les attributs de muxer RKADK_MUXER_REC_TYPE_E: Types d'enregistrement de muxer RKADK_MUXER_TYPE_E: Types de muxer RKADK_MUXER_REQUEST_FILE_NAME_CB: Pointeur pour la fonction demandant les noms de fichiers RKADK_MUXER_STREAM_ATTR_S: Structure pour les attributs de flux de muxer RKADK_MUXER_PRE_RECORD_ATTR_S: Structure pour les attributs de pré-enregistrement RKADK_MUXER_PRE_RECORD_MODE_E: Énumération du mode de pré-enregistrement RKADK_MUXER_PTS_CALLBACK_FN: Pointeur vers la fonction callback d'un frame vidéo timestamp RKADK_MUXER_PTS_INFO_S: Structure pour l'information d'un timestamp RKADK_MUXER_DATA_S: Structure pour l'information d'un packaging RKADK_MUXER_THUMB_INFO_S: Structure pour l'information d'une vignette RKADK_THIRD_MUXER_ATTR_S: Attributs tiers Muxer

#### 3.2.1 RKADK_MUXER_FILE_TYPE_E {#321-rkadk_muxer_file_type_e}

**Description**

Définit le dénombrement des types de fichiers muxer.

**Définition**

```text
typedef enum rkMUXER_TYPE_E {
  RKADK_MUXER_TYPE_MP4 = 0,
  RKADK_MUXER_TYPE_MPEGTS,
  RKADK_MUXER_TYPE_FLV,
  RKADK_MUXER_TYPE_BUTT
} RKADK_MUXER_FILE_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_MUXER_TYPE_MP4 | MP4 |
| RKADK_MUXER_TYPE_MPEGTS | TS |
| RKADK_MUXER_TYPE_FLV | FLV |

**Notes**

Seuls les fichiers MP4 prennent en charge les vignettes de compilation.

#### 3.2.2 RKADK_MUXER_EVENT_E {#322-rkadk_muxer_event_e}

**Description**

Définissez le type de dénombrement d'événements Muxer.

**Définition**

```text
typedef enum rkMUXER_EVENT_E {
  RKADK_MUXER_EVENT_STREAM_START = 0,
  RKADK_MUXER_EVENT_STREAM_STOP,
  RKADK_MUXER_EVENT_FILE_BEGIN,
  RKADK_MUXER_EVENT_FILE_END,
  RKADK_MUXER_EVENT_MANUAL_SPLIT_END,
  RKADK_MUXER_EVENT_ERR_CREATE_FILE_FAIL,
  RKADK_MUXER_EVENT_ERR_WRITE_FILE_FAIL,
  RKADK_MUXER_EVENT_FILE_WRITING_SLOW,
  RKADK_MUXER_EVENT_ERR_CARD_NONEXIST,
  RKADK_MUXER_EVENT_BUTT
} RKADK_MUXER_EVENT_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_MUXER_EVENT_STREAM_START | Démarrer l'enregistrement |
| RKADK_MUXER_EVENT_STREAM_STOP | Arrêter l'enregistrement |
| RKADK_MUXER_EVENT_FILE_BEGIN | Démarrer l'enregistrement d'un nouveau fichier |
| RKADK_MUXER_EVENT_FILE_END | Fin de l'enregistrement du fichier |
| RKADK_MUXER_EVENT_MANUAL_SPLIT_END | Fin de l'enregistrement manuel des fichiers fractionnés |
| RKADK_MUXER_EVENT_ERR_GET_FILENAME | Impossible d'obtenir le nom du fichier |
| RKADK_MUXER_EVENT_ERR_CREATE_FILE_FAIL | Réservé |
| RKADK_MUXER_EVENT_ERR_WRITE_FILE_FAIL | Échec de l'écriture du fichier |
| RKADK_MUXER_EVENT_FILE_WRITING_SLOW | L'écriture des fichiers est lente |
| RKADK_MUXER_EVENT_ERR_CARD_NONEXIST | Carte SD n'existe pas |

**Types de données et interfaces connexes**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.3 RKADK_MUXER_FILE_EVENT_INFO_S {#323-rkadk_muxer_file_event_info_s}

**Description**

Définir la structure d'information des événements liés aux fichiers.

**Définition**

```text
typedef struct {
  RK_CHAR asFileName[RKADK_MUXER_FILE_NAME_LEN];
  RK_U32 u32Duration; // ms
} RKADK_MUXER_FILE_EVENT_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| asFileName | Nom du fichier |
| u32Durée | Durée réelle du fichier enregistré |

**Types de données et interfaces connexes**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.4 RKADK_MUXER_EVENT_INFO_S {#324-rkadk_muxer_event_info_s}

**Description**

Définir la structure d'information de l'événement muxer.

**Définition**

```text
typedef struct {
  RKADK_MUXER_EVENT_E enEvent;
  union {
    RKADK_MUXER_FILE_EVENT_INFO_S stFileInfo;
    RKADK_MUXER_ERROR_EVENT_INFO_S stErrorInfo;
  } unEventInfo;
} RKADK_MUXER_EVENT_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enEvent | Type d'événement enregistré |
| stFileInfo | Informations sur les événements du fichier |
| stErrorInfo | Informations sur l'événement d'erreur (Réservé) |

**Types de données et interfaces connexes**

RKADK_MUXER_EVENT_E RKADK_MUXER_FILE_EVENT_INFO_S

#### 3.2.5 RKADK_MUXER_EVENT_CALLBACK_FN {#325-rkadk_muxer_event_callback_fn}

**Description**

Définir le pointeur de la fonction callback d'événement muxer.

**Définition**

```text
typedef RKADK_VOID (*RKADK_MUXER_EVENT_CALLBACK_FN)(RKADK_MW_PTR pRecorder, const
RKADK_MUXER_EVENT_INFO_S *pstEventInfo);
```

**Types de données et interfaces connexes**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.6 RKADK_REC_MANUAL_SPLIT_ATTR_S {#326-rkadk_rec_manual_split_attr_s}

**Description**

Définir la structure des attributs fractionnés manuellement.

**Définition**

```text
typedef struct {
  RKADK_MUXER_MANUAL_SPLIT_TYPE_E enManualType;               /* maual split type */
  RKADK_U32 u32DurationSec; /* file duration of manual split file */
} MUXER_MANUAL_SPLIT_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enManualType | Type divisé manuellement |
| u32DuréeSec | Durée du fichier vidéo fractionné manuellement |

**Types de données et interfaces connexes**

RKADK_MUXER_MANUAL_SPLIT_TYPE_E RKADK_MUXER_ManualSplit

#### 3.2.7 RKADK_MUXER_MANUAL_SPLIT_TYPE_E {#327-rkadk_muxer_manual_split_type_e}

**Description**

Définir le type de fractionnement manuel.

**Définition**

```text
typedef enum {
  MUXER_PRE_MANUAL_SPLIT,      /* pre manual split type */
  MUXER_NORMAL_MANUAL_SPLIT,   /* normal manual split type */
} RKADK_MUXER_MANUAL_SPLIT_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| MUXER_PRE_MANUAL_SPLIT | Séparer manuellement les fichiers vidéo et pré-enregistrement |
| MUXER_NORMAL_MANUAL_SPLIT | Séparer manuellement les fichiers vidéo |

**Types de données et interfaces connexes**

RKADK_REC_MANUAL_SPLIT_ATTR_S

#### 3.2.8 RKADK_THIRD_MUXER_ATTR_S {#328-rkadk_third_muxer_attr_s}

**Description**

Définit la structure des attributs muxer tiers.

**Définition**

```text
typedef struct {
  RKADK_THIRD_MUXER_INIT_FN pfnMuxerInit;
  RKADK_THIRD_MUXER_DEINIT_FN pfnMuxerDeinit;
  RKADK_THIRD_MUXER_WRITE_VIDEO_FN pfnWriteVideo;
  RKADK_THIRD_MUXER_WRITE_AUDIO_FN pfnWriteAudio;
  RKADK_THIRD_MUXER_GET_THUMB_POS_FN pfnGetThumbPos;
} RKADK_THIRD_MUXER_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pfnMuxerInit | Pointeur de fonction d'initialisation de Muxer tiers |
| pfnMuxerDeinit | Pointeur de fonction anti-initialisation tiers Muxer |
| pfnWriteVideo | Muxer écrit un pointeur de fonction de cadre vidéo |
| pfnWriteAudio | Muxer écrit un pointeur de fonction de cadre audio |
| pfnGetThumbPos | Le tiers Muxer obtient la vignette écrire pointeur de position |

**Notes**

Activer le tiers Muxer, il n'est pas pris en charge pour utiliser RKADK_GetthmInMp4 et RKADK_GetthmInMp4Ex pour obtenir des vignettes vidéo.

**Types de données et interfaces connexes**

RKADK_MUXER_ATTR_S

#### 3.2.9 RKADK_MUXER_ATTR_S {#329-rkadk_muxer_attr_s}

**Description**

Définit la structure des attributs de muxer.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_MUXER_REC_TYPE_E enRecType;
  RKADK_MUXER_TYPE_E enMuxerType;
  RKADK_U32 u32StreamCnt; /* stream cnt */
  RKADK_U32 u32FragKeyFrame;
  RKADK_MUXER_STREAM_ATTR_S
  astStreamAttr[RKADK_MUXER_STREAM_MAX_CNT]; /* array of stream attr */
  RKADK_MUXER_PRE_RECORD_ATTR_S stPreRecordAttr;
  RKADK_MUXER_REQUEST_FILE_NAME_CB pcbRequestFileNames;
  RKADK_MUXER_EVENT_CALLBACK_FN pfnEventCallback;
  RKADK_MUXER_PTS_CALLBACK_FN pfnPtsCallback;
  RKADK_AOV_ATTR_S stAovAttr;
  RKADK_MOUMNT_SDCARD_FN pfnMountSdcard;
  bool bEnableAiisp;
  RKADK_THIRD_MUXER_ATTR_S *pstThirdMuxerAttr;         /* third party muxer attr */
} RKADK_MUXER_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | Identificateur de la caméra |
| enRecType | Type d'enregistrement, le flux tiers muxer ne supporte pas le temps-laps de temps AOV |
| enMuxerType | Type de matrice |
| u32StreamCnt | Nombre de flux de boue |
| u32FragKeyFrame | Indique si le fichier est I-frame tranché |
| astStreamAttr | Attributs de flux Muxer |
| stPreRecordAttr | Attributs préenregistrés |
| pcbRequestFileNames | Pointeur de fonction pour demander le nom des fichiers |
| pfnEventCallback | Pointeur de fonction de rappel d'événement |
| pfnPtsCallback | Pointeur de rappel d'horodatage de l'image vidéo actuelle |
| stAovAttr | AOV(Always On Video) attributs, tiers stream muxer ne prend pas en charge |
| pfnMountSdcard | Pointeur de la fonction de montage Sdcard, doit être réglé en mode AOV time-lapse |
| bEnableAiisp | Indique s'il faut activer Aiisp |
| pstThirdMuxerAttr | Pointeur d'attribut tiers Muxer |

**Types de données et interfaces connexes**

RKADK_MUXER_REC_TYPE_E RKADK_MUXER_TYPE_E RKADK_MUXER_STREAM_ATTR_S RKADK_MUXER_PRE_RECORD_ATTR_S RKADK_MUXER_REQUEST_FILE_NAME_CB

RKADK_MUXER_EVENT_CALLBACK_FN RKADK_MUXER_PTS_CALLBACK_FN RKADK_AOV_ATTR_S RKADK_MOUMNT_SDCARD_FN RKADK_THIRD_MUXER_ATTR_S RKADK_MUXER_Create RKADK_MUXER_ResetParam

#### 3.2.10 RKADK_MUXER_REC_TYPE_E {#3210-rkadk_muxer_rec_type_e}

**Description**

Définir le dénombrement des types d'enregistrements de matrice.

**Définition**

```text
typedef enum {
  RKADK_REC_TYPE_NORMAL = 0, /* normal record */
  RKADK_REC_TYPE_LAPSE,      /* time lapse record */
  RKADK_REC_TYPE_AOV_LAPSE,  /* low power time lapse record */
  RKADK_REC_TYPE_BUTT
} RKADK_MUXER_REC_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_REC_TYPE_NORMAL | Enregistrement normal |
| RKADK_REC_TYPE_LAPSE | Vidéo chronométrée |
| RKADK_REC_TYPE_AOV_LAPSE | Enregistrement de la durée de l'auto-remorque de faible puissance |

**Types de données et interfaces connexes**

Aucune Note Seulement les plateformes RV1126 et RV1106 et RV1126B supportent l'enregistrement time-lapse AOV

#### 3.2.11 RKADK_MUXER_TYPE_E {#3211-rkadk_muxer_type_e}

**Description**

Définit le dénombrement des types de matrices.

**Définition**

```text
typedef enum {
  RKADK_MUXER_TYPE_RECORD = 0,
  RKADK_MUXER_TYPE_THIRD_STREAM,
} RKADK_MUXER_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_MUXER_TYPE_RECORD | Muxer d'enregistrement local |
| RKADK_MUXER_TYPE_THIRD_STREAM | Flux tiers muxer |

**Types de données et interfaces connexes**

RKADK_MUXER_ATTR_S

#### 3.2.12 RKADK_MUXER_REQUEST_FILE_NAME_CB {#3212-rkadk_muxer_request_file_name_cb}

**Description**

Définit le pointeur de fonction callback pour demander des noms de fichiers.

**Définition**

```text
typedef int (*RKADK_MUXER_REQUEST_FILE_NAME_CB)(void *pHandle, char *pcFileName, unsigned
int u32MuxerId);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pHandle | Encodeur pointeur |
| pcFileName | Pointeur de nom de fichier |
| ι 32MuxerId | Numéro d'identification du compteur |

**Types de données et interfaces connexes**

RKADK_MUXER_ATTR_S

#### 3.2.13 RKADK_MUXER_PTS_CALLBACK_FN {#3213-rkadk_muxer_pts_callback_fn}

**Description**

Définit le pointeur de fonction callback pour les horodatages d'images vidéo.

**Définition**

```text
typedef RKADK_VOID (*RKADK_MUXER_PTS_CALLBACK_FN)(const RKADK_MUXER_PTS_INFO_S *pstPtsInfo);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pstPtsInfo | Pointeur vers l'information de l'horodatage d'image vidéo |

**Types de données et interfaces connexes**

RKADK_MUXER_PTS_INFO_S RKADK_MUXER_ATTR_S

#### 3.2.14 RKADK_MUXER_PTS_INFO_S {#3214-rkadk_muxer_pts_info_s}

**Description**

Définit la structure pour l'information de l'horodatage.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_S32 s32MuxerId;
  RKADK_U32 u32ChnId;
  RKADK_U64 u64PTS;
  RKADK_U32 u32Seq;
  const char *pFileName;
} RKADK_MUXER_PTS_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | ID de la caméra |
| S32MuxerId | Numéro d'identification du compteur |
| ι 32CHNId | Chaîne Venc |
| Les | Fenêtre de trame |
| u32Seq | Numéro de séquence du cadre |
| pFileName | Nom du fichier |

**Types de données et interfaces connexes**

RKADK_MUXER_PTS_CALLBACK_FN

#### 3.2.15 RKADK_MUXER_STREAM_ATTR_S {#3215-rkadk_muxer_stream_attr_s}

**Description**

Définit la structure pour les attributs de flux de muxer.

**Définition**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  /* If it is a third-party stream that is not Rockit(such as a network stream),
    * s32ViChn/s32VencChn must set to -1.
  */
  RKADK_S32 s32ViChn;
  RKADK_S32 s32VencChn;
  RKADK_S32 s32ThumbVencChn;
  bool bUseVpss;
  RKADK_U32 u32TimeLenSec; /* record time */
  RKADK_PIP_ATTR_S stPipAttr;
  RKADK_U32 u32GetThumbTime;
  RKADK_U32 u32TrackCnt;   /* track cnt*/
  RKADK_MUXER_TRACK_SOURCE_S
  aHTrackSrcHandle[RKADK_MUXER_TRACK_MAX_CNT]; /* array of track source cnt */
  RKADK_MUXER_FILE_TYPE_E enType;
} RKADK_MUXER_STREAM_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| S32MuxerId | Idées de Muxer |
| S32ViChn | canal Vi, doit être réglé à -1 pour les flux tiers |
| S32VencChn | Canal Venc, doit être réglé à -1 pour les flux tiers |
| S32ThumbVencChn | Canal de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne de la chaîne la chaîne la chaîne de la chaîne de la chaîne la chaîne la chaîne de la chaîne la chaîne la chaîne de la chaîne de la chaîne la chaîne de la chaîne de la chaîne la chaîne la chaîne de la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne la chaîne |
| bUseVpss | Indique s'il faut utiliser Vpss, défini à False pour les flux tiers |
| u32TimeLenSec | Nom du fichier |
| stPipAttr | Attributs image-in-image, non efficace pour les flux tiers |
| u32GetThumbTime | Calage des vignettes intégrées, par défaut 3000ms |
| u32Caisse | Nombre de flux |
| aHTrackSrcHandle | Attributs du flux |
| enType | Type de fichier |

**Types de données et interfaces connexes**

RKADK_MUXER_TRACK_SOURCE_S RKADK_MUXER_FILE_TYPE_E

#### 3.2.16 RKADK_MUXER_TRACK_SOURCE_S {#3216-rkadk_muxer_track_source_s}

**Description**

Définit la structure pour les attributs de flux de muxer.

**Définition**

```text
typedef struct {
  RKADK_TRACK_SOURCE_TYPE_E enTrackType;
  union {
    RKADK_TRACK_VIDEO_SOURCE_INFO_S stVideoInfo; /* <video track info */
    RKADK_TRACK_AUDIO_SOURCE_INFO_S stAudioInfo; /* <audio track info */
  } unTrackSourceAttr;
} RKADK_MUXER_TRACK_SOURCE_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enTrackType | Type de flux |
| stVideoInfo | Attributs du flux vidéo |
| stAudioInfo | Attributs de flux audio |

**Types de données et interfaces connexes**

RKADK_TRACK_SOURCE_TYPE_E RKADK_TRACK_VIDEO_SOURCE_INFO_S RKADK_TRACK_AUDIO_SOURCE_INFO_S

#### 3.2.17 RKADK_TRACK_SOURCE_TYPE_E {#3217-rkadk_track_source_type_e}

**Description**

Définit le type de dénombrement pour les pistes de flux de muxer.

**Définition**

```text
typedef enum {
  RKADK_TRACK_SOURCE_TYPE_VIDEO = 0,
  RKADK_TRACK_SOURCE_TYPE_AUDIO,
  RKADK_TRACK_SOURCE_TYPE_BUTT
} RKADK_TRACK_SOURCE_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_TRACK_SOURCE_TYPE_VIDEO | Flux vidéo |
| RKADK_TRACK_SOURCE_TYPE_AUDIO | Flux audio |

#### 3.2.18 RKADK_TRACK_VIDEO_SOURCE_INFO_S {#3218-rkadk_track_video_source_info_s}

**Description**

Définit les attributs de flux vidéo muxer structure.

**Définition**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_CHAR cPixFmt[RKADK_PIX_FMT_LEN];
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32BitRate;
  RKADK_U32 u32FrameRate;
  RKADK_U32 u32Gop;
  RKADK_U16 u16Profile;
  RKADK_U16 u16Level;
  RKADK_U32 u32ThumbWidth;
  RKADK_U32 u32ThumbHeight;
} RKADK_TRACK_VIDEO_SOURCE_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enCodecType | Type de codage |
| cPixFmt | Format pixel |
| u32Largeur | Largeur de résolution |
| u32Hauteur | Hauteur de résolution |
| u32Taux de débit | Taux du bit |
| u32Taux de risque | Cadre |
| u32Gop | GOP |
| Profil u16 | Profil de codage |
| Niveau u16 | Niveau de codage |
| u32ThumbWidth | Largeur des ongles |
| u32Hauteur du thorax | Hauteur des ongles |

#### 3.2.19 RKADK_TRACK_AUDIO_SOURCE_INFO_S {#3219-rkadk_track_audio_source_info_s}

**Description**

Définit la structure pour les attributs de flux audio muxer.

**Définition**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U16 u32BitWidth;
  RKADK_U32 u32ChnCnt;
  RKADK_U32 u32SampleRate;
  RKADK_U32 u32SamplesPerFrame;
  RKADK_U32 u32Bitrate;
} RKADK_TRACK_AUDIO_SOURCE_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enCodecType | Type de codec |
| u32BitWidth | Largeur du bit |
| C'est un peu comme ça. | Nombre de canaux |
| u32Semple-Tate | Échantillonnage |
| u32SamplesParcadre | Échantillons par cadre |
| u32Bitrate | Débit |

#### 3.2.20 RKADK_MUXER_PRE_RECORD_ATTR_S {#3220-rkadk_muxer_pre_record_attr_s}

**Description**

Définit la structure des attributs pré-enregistrement.

**Définition**

```text
typedef struct {
  RKADK_U32 u32PreRecTimeSec; /* pre record time, unit in second(s) */
  RKADK_U32 u32PreRecCacheTime;
  RKADK_MUXER_PRE_RECORD_MODE_E enPreRecordMode;
} RKADK_MUXER_PRE_RECORD_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32PreRecTimeSec | Durée pré-enregistrement |
| u32PreRecCacheTime | Durée du cache pré-enregistrement |
| enPreRecordMode | Mode pré-enregistrement |

**Types de données et interfaces connexes**

RKADK_MUXER_PRE_RECORD_MODE_E RKADK_MUXER_ATTR_S

**Notes**

u32PreRecCacheTime doit être supérieur ou égal à u32PreRecTimeSec et inclure un GP complet pour obtenir correctement l'image I.

#### 3.2.21 RKADK_MUXER_PRE_RECORD_MODE_E {#3221-rkadk_muxer_pre_record_mode_e}

**Description**

Définit le type de dénombrement pour les modes pré-enregistrement.

**Définition**

```text
typedef enum {
  RKADK_MUXER_PRE_RECORD_NONE = 0,
  RKADK_MUXER_PRE_RECORD_MANUAL_SPLIT, /* manual split file prerecord */
  RKADK_MUXER_PRE_RECORD_SINGLE        /* first file prerecord */
} RKADK_MUXER_PRE_RECORD_MODE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_MUXER_PRE_RECORD_NONE | Pas de préenregistrement |
| RKADK_MUXER_PRE_RECORD_MANUAL_SPLIT | Séparer manuellement le fichier pré-enregistrement |
| RKADK_MUXER_PRE_RECORD_SINGLE | Premier fichier préenregistré |

#### 3.2.22 RKADK_MUXER_DATA_S {#3222-rkadk_muxer_data_s}

**Description**

Définit la structure des données muxer.

**Définition**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  RKADK_S32 s32VencChn;
  int isKeyFrame;
  RKADK_U64 u64Pts;
  RKADK_U32 u32Seq;
  RKADK_U32 u32Len;
  MB_BLK pMbBlk;
} RKADK_MUXER_DATA_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| S32MuxerId | Numéro d'identification du compteur |
| S32VencChn | Canal Venc, muxer de flux tiers doit être réglé à -1 |
| isKeyFrame | Indique si c'est un cadre clé |
| u64Pts | Horodatage de la trame |
| u32Seq | Numéro de séquence du cadre |
| u32Len | Longueur des données de la trame |
| pMbBlk | Pointeur de bloc tampon de cadre |

**Types de données et interfaces connexes**

RKADK_MUXER_WriteVideoFrame RKADK_MUXER_WriteAudioFrame

#### 3.2.23 RKADK_MUXER_THUMB_INFO_S {#3223-rkadk_muxer_thumb_info_s}

**Description**

Définit la structure d'information de la vignette.

**Définition**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  unsigned char* pBuf;
  RKADK_U32 u32Len;
} RKADK_MUXER_THUMB_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| S32MuxerId | Idées de Muxer |
| pBuf | Pointeur de données pour les vignettes |
| u32Len | Longueur des données de la vignette |

**Types de données et interfaces connexes**

RKADK_MUXER_BuildInThumb

## 4. AOV (toujours en vidéo) {#4-aovalways-on-video}

### 4.1 Aperçu général {#41-overview}

AOV (Always On Video) est un enregistrement continu à faible taux d'images basé sur sleep&amp;wake-up. Il peut revenir en mode de fréquence normale en cas d'événement, comme la détection d'IA, le déclencheur PIR, le réveil WIFI, etc. Il est recommandé d'activer la fonction cache de fichier lors de l'utilisation de AOV. Pour l'utilisation du cache de fichiers, veuillez consulter les API RKADK_RECORD_FileCacheInit et RKADK_RECORD_FileCacheDeInit dans le chapitre d'enregistrement de ce document. Afin de réduire la consommation d'énergie en mode d'enregistrement time-lapse AOV, il faut éteindre la sdcard après le sommeil et la sdcard doit être démontée avant que l'application ne s'endormisse. Lorsque le cache de fichier est activé, le cache de fichier essaiera de monter la sdcard lors de l'écriture des fichiers, et effectuera une protection d'écriture de fichier, pour s'assurer que la sdcard ne sera pas démontée pendant le processus d'écriture de fichier. Le processus d'AOV est représenté dans la figure ci-dessous:

![AOV](/docs/rockchip-rkadk/assets/en-p068-figure-01.webp)

### 4.2 Référence API {#42-api-reference}

#### 4.2.1 RKADK_AOV_Init {#421-rkadk_aov_init}

**Description**

Initialisation de l'AOV.

**Grammaire**

```c
int RKADK_AOV_Init(RKADK_AOV_ARG_S *pstAovAttr);
```

**Paramètre**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstAovAttr | Pointeur d'attribut AOV | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Avis**

Il doit être utilisé en conjonction avec RKADK_AOV_DeInit. L'initialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_aov_record_test

** Sujet connexe**

RKADK_AOV_DeInit

#### 4.2.2 RKADK_AOV_DeInit {#422-rkadk_aov_deinit}

**Description**

Déinitialisation de l'AOV.

**Grammaire**

```c
int RKADK_AOV_DeInit();
```

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Avis**

Il doit être utilisé en conjonction avec RKADK_AOV_Init. La déinitialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_aov_record_test

** Sujet connexe**

RKADK_AOV_Init

#### 4.2.3 RKADK_AOV_SetSuspendTime {#423-rkadk_aov_setsuspendtime}

**Description**

Réglez l'heure de sommeil prévue pour l'AOV en ms.

**Grammaire**

```c
int RKADK_AOV_SetSuspendTime(int u32WakeupSuspendTime);
```

**Paramètre**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32WakeupSuspendTime | Temps de sommeil | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_aov_record_test

#### 4.2.4 RKADK_AOV_EnterSleep {#424-rkadk_aov_entersleep}

**Description**

Entrez dans l'AOV.

**Grammaire**

```c
int RKADK_AOV_EnterSleep();
```

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_aov_record_test

#### 4.2.5 RKADK_AOV_WakeupLock {#425-rkadk_aov_wakeuplock}

**Description**

Verrouillez les opérations liées à AOV.

**Grammaire**

```c
void RKADK_AOV_WakeupLock();
```

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Avis**

Doit être utilisé en conjonction avec RKADK_AOV_WakeupUnlock.

**Exemple**

rkadk_aov_record_test

** Sujet connexe**

RKADK_AOV_WakeupUnlock

#### 4.2.6 RKADK_AOV_WakeupUnlock {#426-rkadk_aov_wakeupunlock}

**Description**

Opérations liées à l'AOV sans blocage.

**Grammaire**

```c
void RKADK_AOV_WakeupUnlock();
```

**Exigence**

En-tête : rkadk_aov.h Fichier bibliothèque : librkadk.so

**Avis**

Doit être utilisé en conjonction avec RKADK_AOV_WakeupLock.

**Exemple**

rkadk_aov_record_test

** Sujet connexe**

RKADK_AOV_WakeupLock

### 4.3 Type de données {#43-type-of-data}

Le module AOV fournit principalement les types de données suivants: RKADK_AOV_ARG_S: AOV attribut structure RKADK_AOV_NOTIFY_CALLBACK: AOV notification callback fonction pointeur

#### 4.3.1 RKADK_AOV_ARG_S {#431-rkadk_aov_arg_s}

**Définition**

Définir la structure des attributs AOV.

**définition**

```text
typedef struct {
   RKADK_AOV_NOTIFY_CALLBACK pfnNotifyCallback;
} RKADK_AOV_ARG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pfnNotifyCallback | Pointeur de la fonction de rappel de notification AOV |

[Types de données et interfaces connexes] RKADK_AOV_Init RKADK_AOV_NOTIFY_CALLBACK

#### 4.3.2 RKADK_AOV_NOTIFY_CALLBACK {#432-rkadk_aov_notify_callback}

**Définition**

Définir le pointeur de la fonction de rappel de notification AOV.

**Définition**

```text
typedef void (*RKADK_AOV_NOTIFY_CALLBACK)(RKADK_AOV_EVENT_E enEvent, void *msg);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enEvent | Énumération des événements de notification AOV |
| message | Réserve |

[Types de données et interfaces connexes] RKADK_AOV_ARG_S RKADK_AOV_EVENT_E

#### 4.3.3 RKADK_AOV_EVENT_E {#433-rkadk_aov_event_e}

**Définition**

Définit le dénombrement des événements de notification AOV.

**définition**

```text
typedef enum {
   RKADK_AOV_ENTER_SLEEP = 0,
   RKADK_AOV_EVENT_BUTT
} RKADK_AOV_EVENT_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_AOV_ENTER_SLEEP | Entrez le sommeil de l'AOV |

[Types de données et interfaces connexes]

RKADK_AOV_NOTIFY_CALLBACK

## 5. Photo {#5-photo}

### 5.1 Aperçu général {#51-overview}

Fournit une fonctionnalité de base d'instantané, offrant JPEG encapsulation pour capturer des photos. Les fonctionnalités comprennent : Un seul instantané Plusieurs instantanés JPEG Slice : Encode les données VI dans JPEG dans les segments, qui peuvent enregistrer l'utilisation de la mémoire. Lorsque le JPEG est élargi, utilisez des algorithmes d'interpolation pour agrandir les données VI dans les segments, puis encodez-les dans JPEG dans les segments. Remarque sur la tranche JPEG : La hauteur du segment nécessite un alignement à 16 pixels. Compte tenu de l'effet de couture des images finales, il est recommandé de maintenir le rapport d'aspect de l'image segmentée aussi cohérent que possible avec les images originales. Plus les segments sont nombreux, moins la mémoire est nécessaire, mais le temps de génération d'images augmente. Inversement, lorsque le nombre de segments diminue, la mémoire requise augmente, mais la vitesse de génération d'images s'accélère; le nombre réel de segments dépend de la situation réelle.

### 5.2 Référence API {#52-api-reference}

#### 5.2.1 RKADK_PHOTO_Init {#521-rkadk_photo_init}

**Description**

La tâche de prise de photos est initialisée.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_Init(RKADK_PHOTO_ATTR_S *pstPhotoAttr, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstPhotoAttr | Pointeur d'attribut de tâche photo | Entrée |
| ppHandle | Création du pointeur de tâches photo | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Avis**

L'initialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_photo_test

**Voir aussi**

RKADK_PHOTO_DeInit

#### 5.2.2 RKADK_PHOTO_DeInit {#522-rkadk_photo_deinit}

**Description**

Déinitialisez la tâche de prise de photos.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_DeInit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de la tâche de prise de photo | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Avis**

La déinitialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_photo_test

**Voir aussi**

RKADK_PHOTO_DeInit

#### 5.2.3 RKADK_PHOTO_TakePhoto {#523-rkadk_photo_takephoto}

**Description**

Prenez des photos.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_TakePhoto(RKADK_MW_PTR pHandle, RKADK_TAKE_PHOTO_ATTR_S *pstAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de la tâche de prise de photo | Entrée |
| pstAttr | Attributs photographiques | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PHOTO_TakePhoto ne peut être utilisée qu'après l'initialisation de la tâche d'enregistrement.

**Exemple**

rkadk_photo_test

**Voir aussi**

Non

#### 5.2.4 RKADK_PHOTO_Reset {#524-rkadk_photo_reset}

**Description**

Reconfigurez la tâche de prise de photo.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_Reset(RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| ppHandle | Pointeur de la tâche de prise de photo | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PHOTO_Reset ne peut être utilisée qu'après initialisation de la tâche d'enregistrement. Lors du changement de résolution, réinitialisez la résolution du module Photo dans le fichier ini en utilisant l'API RKADK_PARAM_SetCamParam. RV1126/RV1109 et RK3576 ne prennent pas en charge le changement de résolution dynamique. Vous devez d'abord utiliser RKADK_PHOTO_DeInit, puis configurer la nouvelle résolution, et enfin RKADK_PHOTO_Init à nouveau. Si Photo et d'autres modules partagent le canal VI, la résolution des modules Photo et multiplex doit être commutée simultanément pour éviter les erreurs de résolution VI et VENC.

**Exemple**

rkadk_photo_test

**Voir aussi**

#### 5.2.5 RKADK_PHOTO_GetThmInJpg {#525-rkadk_photo_getthminjpg}

**Description**

Obtenez les données miniatures à partir d'un fichier JPG.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_GetThmInJpg(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_JPG_THUMB_TYPE_E eThmType, RKADK_U8 *pu8Buf, RKADK_U32 *pu32Size);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pszFileName | Chemin du fichier JPG | Entrée |
| eThmType | Type de vignette | Entrée |
| pu8Buf | Entrée : pointeur de stockage des données miniatures, sortie : données miniatures réelles | Entrée/sortie |
| taille | Entrée: longueur de pu8Buf , sortie: longueur des données réelles de vignette | Entrée/sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

Non.

#### 5.2.6 RKADK_PHOTO_GetThmInJpgEx {#526-rkadk_photo_getthminjpgex}

**Description**

JPG Thumbnail obtenant une interface étendue : obtenez les données de vignettes à partir d'un fichier JPG, supportant la spécification du type de vignette de sortie et de résolution. Il doit être utilisé avec RKADK_PHOTO_ThumbBufFree.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_GetThmInJpgEx(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_JPG_THUMB_TYPE_E eThmType, RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pszFileName | Chemin du fichier JPG | Entrée |
| eThmType | Type de vignette | Entrée |
| pstThumbAttr | Pointeur de structure de l'attribut Thumbnail | Entrée/sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

RKADK_PHOTO_ThumbBufFree

#### 5.2.7 RKADK_PHOTO_ThumbBufFree {#527-rkadk_photo_thumbbuffree}

**Description**

Relâchez la mémoire demandée par RKADK_PHOTO_GetThmInJpgEx. Il doit être utilisé avec RKADK_PHOTO_GetThmInJpgEx.

**Syntaxe**

```c
RKADK_S32 RKADK_PHOTO_ThumbBufFree(RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstThumbAttr | Pointeur de structure de l'attribut Thumbnail | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_photo.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_thumb_test

**Voir aussi**

RKADK_PHOTO_GetThmInJpgEx

#### 5.2.8 RKADK_MEDIA_SetVencRotation {#528-rkadk_media_setvencrotation}

**Description**

Réglez la rotation du canal VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_MEDIA_SetVencRotation(RKADK_U32 u32CamId, ROTATION_E enRotation, RKADK_STREAM_TYPE_E enStreamType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enRotation | Angle de rotation | Entrée |
| enStreamType | Type de flux | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_media_comm.h Fichier bibliothèque : librkadk.so

#### 5.2.9 RKADK_MEDIA_ToggleVencMirror {#529-rkadk_media_togglevencmirror}

**Description**

Réglez le miroir de canal VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_MEDIA_ToggleVencMirror(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool mirror);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enStreamType | Type de flux | Entrée |
| miroir | Indique s'il faut activer le miroir | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_media_comm.h Fichier bibliothèque : librkadk.so

#### 5.2.10 RKADK_MEDIA_ToggleVencFlip {#5210-rkadk_media_togglevencflip}

**Description**

Réglez le canal VENC Flip.

**Syntaxe**

```c
RKADK_S32 RKADK_MEDIA_ToggleVencFlip(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool flip);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enStreamType | Type de flux | Entrée |
| Flip | Indique s'il faut activer flip | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_media_comm.h Fichier bibliothèque : librkadk.so

### 5.3 Type de données {#53-type-of-data}

Le module caméra fournit principalement les types de données suivants : RKADK_PHOTO_TYPE_E : Recensement de type photo RKADK_PHOTO_SINGLE_ATTR_S : Structure d'attributs snapshots simples RKADK_PHOTO_MULTIPLE_ATTR_S : Structure d'attributs multi snapshots RKADK_PHOTO_RECV_DATA_S : Structure de données photos RKADK_PHOTO_DATA_RECV_FN_PTR : Pointeur de fonction récepteur de données photos RKADK_TAKE_PHOTO_ATTR_S : Structure d'attributs photos RKADK_PHOTO_ATTR_S : Structure d'attributs de tâches photos RKADK_JPG_THUMB_TYPE_E : Type de vignette JPG enumeration RKADK_THUMB_TYPE_E: Enumeration de type miniature de sortie RKADK_THUMB_ATTR_S: Structure de l'attribut Thumbnail ROTATION_E: Enumeration de type rotation RKADK_PHOTO_FMT_CHANGE_S: Structure du paramètre de conversion de format, utilisée pour la conversion de format FBC0/NV16

#### 5.3.1 RKADK_PHOTO_TYPE_E {#531-rkadk_photo_type_e}

**Description**

Définir le dénombrement de type photo.

**Définition**

```text
typedef enum {
  RKADK_PHOTO_TYPE_SINGLE = 0,
  RKADK_PHOTO_TYPE_MULTIPLE,
  RKADK_PHOTO_TYPE_LAPSE, // TODO
  RKADK_PHOTO_TYPE_BUTT
} RKADK_PHOTO_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_PHOTO_TYPE_SINGLE | Mode instantané unique |
| RKADK_PHOTO_TYPE_MULTIPLE | Mode de plusieurs instantanés |
| RKADK_PHOTO_TYPE_LAPSE | Photographie en décalage horaire (Réservé) |

**Types de données et interfaces connexes**

RKADK_TAKE_PHOTO_ATTR_S

#### 5.3.2 RKADK_PHOTO_SINGLE_ATTR_S {#532-rkadk_photo_single_attr_s}

**Description**

Définir la structure d'attribut photo unique.

**Définition**

```text
typedef struct {
  // TODO
  RKADK_S32 s32Time_sec;
} RKADK_PHOTO_SINGLE_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| s32Time_sec | Réservé |

**Types de données et interfaces connexes**

RKADK_TAKE_PHOTO_ATTR_S

#### 5.3.3 RKADK_PHOTO_MULTIPLE_ATTR_S {#533-rkadk_photo_multiple_attr_s}

**Description**

Définir la structure de l'attribut multi photos.

**Définition**

```text
typedef struct {
  /* s32Count is -1 that means continuous photo, larger than 0 that meas photo
   * number */
  RKADK_S32 s32Count;
} RKADK_PHOTO_MULTIPLE_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| s32Combien | Nombre de prises de photos continues, -1 signifie prise de photos continues jusqu'à ce que RKADK_PHOTO_DeInit soit appelé |

**Types de données et interfaces connexes**

RKADK_TAKE_PHOTO_ATTR_SS

#### 5.3.4 RKADK_PHOTO_THUMB_ATTR_S {#534-rkadk_photo_thumb_attr_s}

**Description**

Définir la structure des attributs du paramètre miniature.

**Définition**

```text
#define RKADK_MPF_LARGE_THUMB_NUM_MAX 2  /* Supports the maximum number of MPF thumbnails to
be generated simultaneously */

typedef struct rkSIZE_S {
  RK_U32 u32Width;               /* Thumbnail width*/
  RK_U32 u32Height;              /* Thumbnail height */
} SIZE_S;

typedef enum {
  RKADK_PHOTO_MPF_SINGLE = 0,    /* Single MPF thumbnail */
  RKADK_PHOTO_MPF_MULTI,         /* Multiple MPF thumbnails */
  RKADK_PHOTO_MPF_BUTT
} RKADK_PHOTO_MPF_MODE_E;

typedef struct {
  RKADK_U8 u8LargeThumbNum;      /* Number of generated MPF thumbnails*/
  SIZE_S astLargeThumbSize[RKADK_MPF_LARGE_THUMB_NUM_MAX];  /* Each thumbnail resolution */
} RKADK_PHOTO_MPF_CFG_S;
typedef struct {
  RKADK_PHOTO_MPF_MODE_E eMode;  /* MPF thumbnail mode */
  RKADK_PHOTO_MPF_CFG_S sCfg;    /* MPF thumbnail configuration */
} RKADK_PHOTO_MPF_ATTR_S;

typedef struct {
  RKADK_BOOL bSupportDCF; /* Fixed resolution: 160 * 120 jpg */
  RKADK_PHOTO_MPF_ATTR_S stMPFAttr;
} RKADK_PHOTO_THUMB_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bSupportDCF | Indique s'il faut générer des vignettes DCF (résolution fixe 160*120) |
| stMPFAttr | Paramètres de l'attribut miniature de MPF |

**Types de données et interfaces connexes**

RKADK_PHOTO_ATTR_S

#### 5.3.5 RKADK_PHOTO_RECV_DATA_S {#535-rkadk_photo_recv_data_s}

**Description**

Définir la structure des données photo.

**Définition**

```text
typedef struct {
  RKADK_U8 *pu8DataBuf;
  RKADK_U32 u32DataLen;
  RKADK_U32 u32CamId;
  bool bStreamEnd;
  void *userdata;
} RKADK_PHOTO_RECV_DATA_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pu8DataBuf | Pointeur de données |
| u32DataLen | Longueur des données |
| u32CamId | ID de la caméra |
| bStreamEnd | Si le flux de données se termine, principalement utilisé pour JPEG Slice |
| Données utilisateur | Pointeur de données utilisateur |

**Types de données et interfaces connexes**

RKADK_PHOTO_DATA_RECV_FN_PTR

#### 5.3.6 RKADK_PHOTO_DATA_RECV_FN_PTR {#536-rkadk_photo_data_recv_fn_ptr}

**Description**

Définir le pointeur de la fonction réception des données de la caméra.

**Définition**

```text
typedef void (*RKADK_PHOTO_DATA_RECV_FN_PTR)(RKADK_PHOTO_RECV_DATA_S *pstData);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pstData | Pointeur de données |

**Types de données et interfaces connexes**

RKADK_PHOTO_RECV_DATA_S RKADK_PHOTO_ATTR_S

#### 5.3.7 RKADK_TAKE_PHOTO_ATTR_S {#537-rkadk_take_photo_attr_s}

**Description**

Définir la structure de l'attribut photo.

**Définition**

```text
typedef struct {
  RKADK_PHOTO_TYPE_E enPhotoType;
  union tagPhotoTypeAttr {
    RKADK_PHOTO_SINGLE_ATTR_S stSingleAttr;
    RKADK_PHOTO_LAPSE_ATTR_S stLapseAttr; // TODO
    RKADK_PHOTO_MULTIPLE_ATTR_S stMultipleAttr;
  } unPhotoTypeAttr;
} RKADK_TAKE_PHOTO_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enPhotoType | Type de photo |
| stSingleAttr | attribut de paramètre photo unique |
| stMultipleAttr | attribut paramètre multi photos |
| stLapseAttr | attribut de paramètre photo chronométré (Réservé) |

**Types de données et interfaces connexes**

RKADK_PHOTO_TYPE_E RKADK_PHOTO_SINGLE_ATTR_S RKADK_PHOTO_MULTIPLE_ATTR_S RKADK_PHOTO_TakePhoto

#### 5.3.8 RKADK_PHOTO_FMT_CHANGE_S {#538-rkadk_photo_fmt_change_s}

**Description**

Définir la structure des paramètres de conversion de format, utilisée pour la conversion de format FBC0/NV16

**Définition**

```text
typedef struct {
  RKADK_U32 u32VencChn;
  RKADK_U32 u32VdecChn;

  //format change venc parameter
  RKADK_U32 u32BitRate;   //default 4M
  RKADK_U32 u32Profile;   //default 77
} RKADK_PHOTO_FMT_CHANGE_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| Les données sont disponibles sur le site web de l'Agence. | ID de canal VENC utilisé pour la conversion de format |
| UD2VdecChn | ID de canal VDEC utilisé pour la conversion du format |
| u32Taux de débit | Encodage du débit, par défaut 4M |
| u32Profil | Niveau de codage, par défaut 77 |

**Types de données et interfaces connexes**

RKADK_PHOTO_ATTR_S RKADK_PHOTO_Init

#### 5.3.9 RKADK_PHOTO_ATTR_S {#539-rkadk_photo_attr_s}

**Description**

Définir la structure de l'attribut de tâche photo.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_PHOTO_THUMB_ATTR_S stThumbAttr;
  RKADK_PHOTO_DATA_RECV_FN_PTR pfnPhotoDataProc;
  void *userdata;
  RKADK_POST_ISP_ATTR_S *pstPostIspAttr;
  RKADK_PHOTO_FMT_CHANGE_S stFmtChange;
} RKADK_PHOTO_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | ID de la caméra |
| stThumbAttr | attribut paramètre Thumbnail |
| pfnPhotoDataProc | Pointeur de la fonction callback de réception des données photo |
| Données utilisateur | Pointeur de données utilisateur |
| pstPostIspAttr | Post AI attributs de ISP |
| stFmtChange | Paramètres de conversion de format pour la conversion de format FBC0/NV16 |

**Types de données et interfaces connexes**

RKADK_PHOTO_THUMB_ATTR_S RKADK_PHOTO_DATA_RECV_FN_PTR RKADK_POST_ISP_ATTR_S RKADK_PHOTO_FMT_CHANGE_S RKADK_PHOTO_Init

#### 5.3.10 RKADK_JPG_THUMB_TYPE_E {#5310-rkadk_jpg_thumb_type_e}

**Description**

Définit le dénombrement de type miniature JPG.

**Définition**

```text
typedef enum {
  RKADK_JPG_THUMB_TYPE_DCF,
  RKADK_JPG_THUMB_TYPE_MFP1,
  RKADK_JPG_THUMB_TYPE_MFP2,
  RKADK_JPG_THUMB_TYPE_BUTT
} RKADK_JPG_THUMB_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_JPG_THUMB_TYPE_DCF | Minimelle du DCF |
| RKADK_JPG_THUMB_TYPE_MFP1 | Minimelle MPF1 |
| RKADK_JPG_THUMB_TYPE_MFP2 | Minimelle MPF2 |

**Types de données et interfaces connexes**

RKADK_PHOTO_GetThmInJpg RKADK_PHOTO_GetThmInJpgEx

#### 5.3.11 RKADK_THUMB_TYPE_E {#5311-rkadk_thumb_type_e}

**Description**

Définit le type de vignette de sortie en énumération.

**Définition**

```text
typedef enum {
  RKADK_THUMB_TYPE_NV12 = 0,
  RKADK_THUMB_TYPE_JPEG,
  RKADK_THUMB_TYPE_RGB565,
  RKADK_THUMB_TYPE_RGBA8888,
  RKADK_THUMB_TYPE_BGRA8888
} RKADK_THUMB_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_THUMB_TYPE_NV12 | miniatures de sortie au format NV12 |
| RKADK_THUMB_TYPE_JPEG | vignettes de sortie au format JPG |
| RKADK_THUMB_TYPE_RGB565 | miniatures de sortie au format RGB565 |
| RKADK_THUMB_TYPE_RGBA8888 | miniatures de sortie au format RGBA9888 |
| RKADK_THUMB_TYPE_BGRA8888 | miniatures de format de sortie dans BGRA8888 |

**Types de données et interfaces connexes**

RKADK_THUMB_ATTR_S RKADK_GetThmInMp4Ex RKADK_PHOTO_GetThmInJpgEx

#### 5.3.12 RKADK_THUMB_ATTR_S {#5312-rkadk_thumb_attr_s}

**Description**

Définir la structure de l'attribut miniature.

**Définition**

```text
typedef struct {
  RKADK_THUMB_TYPE_E enType;
  // 4 alignment
  RKADK_U32 u32Width;
  // 2 alignment
  RKADK_U32 u32Height;
  // 4 alignment
  RKADK_U32 u32VirWidth;
  // 2 alignment
  RKADK_U32 u32VirHeight;
  RKADK_U8 *pu8Buf;
  RKADK_U32 u32BufSize;
} RKADK_THUMB_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enType | Le type de vignette souhaité |
| u32Largeur | Saisissez la largeur de vignette souhaitée et affichez la largeur réelle de vignette |
| u32Hauteur | Saisissez la hauteur de vignette souhaitée et affichez la hauteur réelle de vignette |
| u32VirWidth | Saisissez la largeur virtuelle souhaitée de la vignette et affichez la largeur virtuelle réelle de la vignette |
| u32Hauteur du véhicule | Saisissez la hauteur virtuelle souhaitée de la vignette et affichez la hauteur virtuelle réelle de la vignette |
| pu8Buf | Pointeur de données pour les vignettes |
| Taille u32BufSize | Longueur des données de la vignette |

**Types de données et interfaces connexes**

RKADK_THUMB_TYPE_E

RKADK_GetThmInMp4Ex RKADK_PHOTO_GetThmInJpgEx

#### 5.3.13 ROTATION_E {#5313-rotation_e}

**Description**

Définit un dénombrement des types de rotation.

**Définition**

```text
typedef enum rkROTATION_E {
    ROTATION_0        = 0,
    ROTATION_90       = 1,
    ROTATION_180      = 2,
    ROTATION_270      = 3,
    ROTATION_BUTT
} ROTATION_E;
```

**Types de données et interfaces connexes**

RKADK_MEDIA_SetVencRotation

## 6. Aperçu à distance {#6-remote-preview}

### 6.1 Aperçu {#61-overview}

Il fournit des interfaces de callback pour la prévisualisation pour obtenir des informations vidéo et audio, démarrer et arrêter VENC, démarrer et arrêter AENC, et enregistrer les fonctions pour le traitement des données audio et vidéo.

### 6.2 Référence de l'API {#62-api-reference}

#### 6.2.1 RKADK_STREAM_VideoInit {#621-rkadk_stream_videoinit}

**Description**

Initialiser le module vidéo : VI, VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_VideoInit(RKADK_STREAM_VIDEO_ATTR_S *pstVideoAttr, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstVideoAttr | Pointeur d'attribut vidéo | Entrée |
| ppHandle | Création du pointeur de tâches vidéo | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

L'initialisation répétée du module vidéo n'est pas prise en charge.

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_VideoDeInit

#### 6.2.2 RKADK_STREAM_VideoDeInit {#622-rkadk_stream_videodeinit}

**Description**

Déinitialiser les modules vidéo: VI, VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_VideoDeInit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches vidéo | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

La déinitialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_VideoInit

#### 6.2.3 RKADK_STREAM_VencStart {#623-rkadk_stream_vencstart}

**Description**

Activer VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_VencStart(RKADK_MW_PTR pHandle, RKADK_S32 s32FrameCnt);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches vidéo | Entrée |
| s32FrameCnt | Spécifiez le nombre de cadres d'images à recevoir, -1 signifie une réception infinie jusqu'à ce que VencStop soit appelé | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_STREAM_VencStart ne peut être appelée qu'après l'initialisation du module vidéo. Après avoir appelé RKADK_STREAM_VencStart, activez la fonction de callback de données VENC pour commencer à recevoir des données.

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_VencStop

#### 6.2.4 RKADK_STREAM_VencStop {#624-rkadk_stream_vencstop}

**Description**

Désactive VENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_VencStop(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches vidéo | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_VencStart

#### 6.2.5 RKADK_STREAM_VideoReset {#625-rkadk_stream_videoreset}

**Description**

Reconfigurer la vidéo du flux.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_VideoReset(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches vidéo | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_STREAM_VideoReset ne peut être utilisée qu'après RKADK_STREAM_VideoInit. Lors du changement de résolution, de fréquence d'image, de débit binaire, de type encodant ou d'enregistrement, réinitialisez les paramètres du module Aperçu dans le fichier ini en utilisant l'API RKADK_PARAM_SetCamParam. RV1126/RV1109 et RK3576 ne prennent pas en charge le changement dynamique de résolution et le type d'encodage. Vous devez d'abord utiliser RKADK_STREAM_VideoDeInit, puis configurer la nouvelle résolution ou le type d'encodage, et enfin RKADK_STREAM_VideoInit à nouveau. Si Preview et d'autres modules partagent le canal VI, la résolution des modules Preview et multiplexing doivent être commutées simultanément pour éviter les erreurs de résolution VI et VENC.

**Exemple**

rkadk_stream_test

#### 6.2.6 RKADK_STREAM_GetVideoInfo {#626-rkadk_stream_getvideoinfo}

**Description**

Obtenez des informations vidéo.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_GetVideoInfo(RKADK_U32 u32CamId, RKADK_VIDEO_INFO_S *pstVideoInfo);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pstVideoInfo | Pointeur de structure d'information vidéo | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_stream_test

**Voir aussi**

Aucun

#### 6.2.7 RKADK_STREAM_AudioInit {#627-rkadk_stream_audioinit}

**Description**

Initialiser les modules audio : AI, AENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_AudioInit(RKADK_STREAM_AUDIO_ATTR_S *pstAudioAttr, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstAudioAttr | Pointeur d'attribut audio | Entrée |
| ppHandle | Création d'un pointeur de tâches audio | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

L'initialisation répétée du module Audio n'est pas prise en charge.

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_AudioDeInit

#### 6.2.8 RKADK_STREAM_AudioDeInit {#628-rkadk_stream_audiodeinit}

**Description**

Déinitialisez les modules audio : AI, AENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_AudioDeInit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches audio | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_AudioInit

#### 6.2.9 RKADK_STREAM_AencStart {#629-rkadk_stream_aencstart}

**Description**

Activer AENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_AencStart(RKADK_MW_PTR *pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches audio | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_STREAM_AencStart ne peut être appelée qu'après l'initialisation du module Audio. Après avoir appelé RKADK_STREAM_AencStart, activez la fonction de callback de données AENC pour commencer à recevoir des données.

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_AencStop

#### 6.2.10 RKADK_STREAM_AencStop {#6210-rkadk_stream_aencstop}

**Description**

Désactivez AENC.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_AencStop(RKADK_MW_PTR *pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches audio | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_stream_test

**Voir aussi**

RKADK_STREAM_AencStart

#### 6.2.11 RKADK_STREAM_GetAudioInfo {#6211-rkadk_stream_getaudioinfo}

**Description**

Obtenez des informations audio.

**Syntaxe**

```c
RKADK_S32 RKADK_STREAM_GetAudioInfo(RKADK_MW_PTR *pHandle, RKADK_AUDIO_INFO_S *pstAudioInfo);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de tâches audio | Entrée |
| pstAudioInfo | Pointeur de structure d'information audio | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_stream.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_stream_test

**Voir aussi**

Aucun

### 6.3 Type de données {#63-type-of-data}

Le module de lecture fournit principalement les types de données suivants : RKADK_CODEC_TYPE_E : Encoding format énumération RKADK_VENC_DATA_PROC_FUNC : VENC data callback fonction pointer RKADK_VIDEO_STREAM_S : Video data stream structure RKADK_VENC_DATA_PACK_S : VENC data package structure RKADK_VENC_DATA_TYPE_S : VENC paquet type RKADK_VIDEO_INFO_S : Video information structure RKADK_STREAM_VIDEO_ATTR_S : Video task attribut structure RKADK_AUDIO_DATA_PROC_FUNC: Pointeur de fonction callback de données audio RKADK_AUDIO_STREAM_S: Structure de données audio RKADK_AUDIO_INFO_S: Structure d'information audio RKADK_STREAM_AUDIO_ATTR_S: Structure d'attributs de tâches audio

#### 6.3.1 RKADK_CODEC_TYPE_E {#631-rkadk_codec_type_e}

**Description**

Définir le type de dénombrement du format d'encodage. L'encodage audio ne prend pas en charge AAC par défaut.

**Définition**

```text
typedef enum {
  //Video
  RKADK_CODEC_TYPE_H264 = 0,
  RKADK_CODEC_TYPE_H265,
  RKADK_CODEC_TYPE_MJPEG,
  RKADK_CODEC_TYPE_JPEG,

  //Audio
  RKADK_CODEC_TYPE_G711A,
  RKADK_CODEC_TYPE_G711U,
  RKADK_CODEC_TYPE_G726,
  RKADK_CODEC_TYPE_MP2,
  RKADK_CODEC_TYPE_MP3,
  RKADK_CODEC_TYPE_ACC,
  RKADK_CODEC_TYPE_PCM,
  RKADK_CODEC_TYPE_BUTT
} RKADK_CODEC_TYPE_E;
```

#### 6.3.2 RKADK_VENC_DATA_PROC_FUNC {#632-rkadk_venc_data_proc_func}

**Description**

Définir le pointeur de la fonction de rappel des données VENC.

**Définition**

```text
typedef RKADK_S32 (*RKADK_VENC_DATA_PROC_FUNC)(RKADK_VIDEO_STREAM_S *pVStreamData);
```

**Types de données et interfaces connexes**

RKADK_VIDEO_STREAM_S

#### 6.3.3 RKADK_VIDEO_STREAM_S {#633-rkadk_video_stream_s}

**Description**

Définir la structure du flux vidéo.

**Définition**

```text
typedef struct {
  RKADK_VENC_DATA_PACK_S astPack; /* stream pack attribute */
  RKADK_U32 u32Seq;               /* the list number of stream */
  RKADK_BOOL bEndOfStream;        /* frame end flag */
  RKADK_U32 u32CamId;
} RKADK_VIDEO_STREAM_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| astPack | Structure du paquet |
| u32Seq | ID de séquence du paquet |
| bEndOfStream | Réservé |
| u32CamId | ID de la caméra |

**Types de données et interfaces connexes**

RKADK_VENC_DATA_PACK_S RKADK_VENC_DATA_PROC_FUNC

#### 6.3.4 RKADK_VENC_DATA_PACK_S {#634-rkadk_venc_data_pack_s}

**Description**

Définir la structure du paquet VENC.

**Définition**

```text
typedef struct {
  RKADK_U8 *apu8Addr;                /* the virtual address of stream */
  RKADK_U32 au32Len;                 /* the length of stream */
  RKADK_U64 u64PTS;                  /* time stamp */
  RKADK_VENC_DATA_TYPE_S stDataType; /* the type of stream */
} RKADK_VENC_DATA_PACK_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| apu8Addr | Pointeur de données |
| au32Len | Longueur des données |
| Les | Timbre |
| stDataType | Type de données |

**Types de données et interfaces connexes**

RKADK_VENC_DATA_TYPE_S RKADK_VIDEO_STREAM_S

#### 6.3.5 RKADK_VENC_DATA_TYPE_S {#635-rkadk_venc_data_type_s}

**Description**

Définir le type de paquet VENC.

**Définition**

```text
/* the nalu type of H264 */
typedef enum {
  RKADK_H264E_NALU_BSLICE = 0,   /* B SLICE types */
  RKADK_H264E_NALU_PSLICE = 1,   /* P SLICE types */
  RKADK_H264E_NALU_ISLICE = 2,   /* I SLICE types */
  RKADK_H264E_NALU_IDRSLICE = 5, /* IDR SLICE types */
  RKADK_H264E_NALU_SEI = 6,      /* SEI types */
  RKADK_H264E_NALU_SPS = 7,      /* SPS types */
  RKADK_H264E_NALU_PPS = 8,      /* PPS types */
  RKADK_H264E_NALU_BUTT
} RKADK_H264E_NALU_TYPE_E;
/* the nalu type of H265 */
typedef enum {
  RKADK_H265E_NALU_BSLICE = 0,    /* B SLICE types */
  RKADK_H265E_NALU_PSLICE = 1,    /* P SLICE types */
  RKADK_H265E_NALU_ISLICE = 2,    /* I SLICE types */
  RKADK_H265E_NALU_IDRSLICE = 19, /* IDR SLICE types */
  RKADK_H265E_NALU_VPS = 32,      /* VPS types */
  RKADK_H265E_NALU_SPS = 33,      /* SPS types */
  RKADK_H265E_NALU_PPS = 34,      /* PPS types */
  RKADK_H265E_NALU_SEI = 39,      /* SEI types */
  RKADK_H265E_NALU_BUTT
} RKADK_H265E_NALU_TYPE_E;

typedef struct {
  RKADK_CODEC_TYPE_E enPayloadType;      /* H.264/H.265/JPEG/MJPEG */
  union {
    RKADK_H264E_NALU_TYPE_E enH264EType; /* H264E NALU types */
    RKADK_H265E_NALU_TYPE_E enH265EType; /* H265E NALU types */
    RKADK_JPEGE_PACK_TYPE_E enJPEGEType; /* TODO: JPEGE PACK types*/
  };
} RKADK_VENC_DATA_TYPE_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enPayloadType | Type de codage |
| enH264EType | Type de paquet encodé H264 |
| enH265EType | Type de paquet encodé H265 |
| enJPEGEType | Réservé |

**Types de données et interfaces connexes**

RKADK_CODEC_TYPE_E RKADK_VENC_DATA_PACK_S

#### 6.3.6 RKADK_VIDEO_INFO_S {#636-rkadk_video_info_s}

**Description**

Définir la structure d'information vidéo.

**Définition**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32BitRate;
  RKADK_U32 u32FrameRate;
  RKADK_U32 u32Gop;
} RKADK_VIDEO_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enPayloadType | Type de codage |
| u32Largeur | Largeur de résolution |
| u32Hauteur | Hauteur de résolution |
| u32Taux de débit | Taux de change |
| u32Taux de risque | Taux de couverture |
| u32Gop | Intervalle de trame |

**Types de données et interfaces connexes**

RKADK_CODEC_TYPE_E RKADK_STREAM_GetVideoInfo

#### 6.3.7 RKADK_STREAM_VIDEO_ATTR_S {#637-rkadk_stream_video_attr_s}

**Description**

Définir la structure de l'attribut de tâche vidéo.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_VENC_DATA_PROC_FUNC pfnDataCB;
} RKADK_STREAM_VIDEO_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | ID de la caméra |
| pfnDataCB | Fonction de callback de sortie de données vidéo |

**Types de données et interfaces connexes**

RKADK_VENC_DATA_PROC_FUNC RKADK_STREAM_VideoInit

#### 6.3.8 RKADK_AUDIO_DATA_PROC_FUNC {#638-rkadk_audio_data_proc_func}

**Description**

Définir le pointeur de la fonction de rappel des données AENC.

**Définition**

```text
typedef RKADK_S32 (*RKADK_AUDIO_DATA_PROC_FUNC)(RKADK_AUDIO_STREAM_S *pAStreamData);
```

**Types de données et interfaces connexes**

RKADK_AUDIO_STREAM_S

#### 6.3.9 RKADK_AUDIO_STREAM_S {#639-rkadk_audio_stream_s}

**Description**

Définir la structure de flux de données audio.

**Définition**

```text
typedef struct {
  RKADK_U8 *pStream;      /* the virtual address of stream */
  RKADK_U32 u32Len;       /* stream lenth, by bytes */
  RKADK_U64 u64TimeStamp; /* frame time stamp */
  RKADK_U32 u32Seq;       /* frame seq, if stream is not a valid frame,u32Seq is 0 */
  RKADK_CODEC_TYPE_E enType;
} RKADK_AUDIO_STREAM_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pStream | Pointeur de données |
| u32Len | Longueur des données |
| U64TimeStamp | Timbre |
| u32Seq | Numéro de série |
| enType | Type d'encodage de données audio |

**Types de données et interfaces connexes**

RKADK_AUDIO_DATA_PROC_FUNC

#### 6.3.10 RKADK_AUDIO_INFO_S {#6310-rkadk_audio_info_s}

**Description**

Définir la structure d'information audio.

**Définition**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32ChnCnt;
  RKADK_U32 u32SampleRate;
  RKADK_U32 u32AvgBytesPerSec;
  RKADK_U32 u32SamplesPerFrame;
  RKADK_U16 u16SampleBitWidth;
} RKADK_AUDIO_INFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enPayloadType | Type de codage |
| UCJCHNCntt | Nombre de chaînes |
| u32Semple-Tate | Taux d'échantillonnage |
| u32AvgBytesPerSec | Taux d'octets |
| u32SamplesParcadre | Nombre d'échantillons par cadre |
| u16SempleBitWidth | Nombre de bits par échantillon |

**Types de données et interfaces connexes**

RKADK_CODEC_TYPE_E RKADK_STREAM_GetAudioInfo

#### 6.3.11 RKADK_STREAM_AUDIO_ATTR_S {#6311-rkadk_stream_audio_attr_s}

**Description**

Définir la structure des attributs de tâches Audio.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_AUDIO_DATA_PROC_FUNC pfnPcmDataCB;
  RKADK_AUDIO_DATA_PROC_FUNC pfnAencDataCB;
} RKADK_STREAM_AUDIO_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | ID de la caméra |
| enCodecType | Type de codage |
| pfnPcmDataCB | Fonction de rappel de sortie de données PCM |
| pfnAencDataCB | Fonction de callback audio de sortie de données codée |

**Types de données et interfaces connexes**

RKADK_AUDIO_DATA_PROC_FUNC RKADK_STREAM_AudioInit

## 7. Joueur {#7-player}

### 7.1 Aperçu général {#71-overview}

Il fournit des fichiers audio et vidéo locaux, des fonctions de lecture en flux réseau RTSP et prend en charge les opérations de contrôle de la lecture de base : lecture, pause, recherche et capture d'écran. La fonction Player est compatible avec les plateformes RV1109/RV1126, RV1103/RV1103, RK3308 et RK3506. RV1109/RV1126 utilise le décodage du matériel, et d'autres plateformes utilisent le décodage logiciel.

### 7.2 Référence de l'API {#72-api-reference}

#### 7.2.1 RKADK_PLAYER_Create {#721-rkadk_player_create}

**Description**

Créez un joueur.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Create(RKADK_MW_PTR *ppPlayer, RKADK_PLAYER_CFG_S *pstPlayCfg);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| ppPlayer | Création du pointeur de lecteur | Sortie |
| pstPlayCfg | Propriétés du lecteur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

La création répétée du même joueur n'est pas prise en charge.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Destroy

#### 7.2.2 RKADK_PLAYER_Destroy {#722-rkadk_player_destroy}

**Description**

Détruisez le joueur.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Destroy(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

La destruction répétée du même joueur n'est pas prise en charge.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Create

#### 7.2.3 RKADK_PLAYER_SetDataSource {#723-rkadk_player_setdatasource}

**Description**

Définissez le chemin du fichier à lire. Lorsque Player permet la bibliothèque demuxer tierce partie, RKADK_PLAYER_SetDataParam doit être utilisé.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SetDataSource(RKADK_MW_PTR pPlayer, const RKADK_CHAR *pszfilePath);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| pszfilePath | Le chemin du fichier à lire | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PLAYER_SetDataSource ne peut être appelée qu'après la création du lecteur.

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.4 RKADK_PLAYER_SetDataParam {#724-rkadk_player_setdataparam}

**Description**

Définissez les paramètres audio et vidéo du fichier à lire. Utilisez cette interface lorsque le lecteur active la bibliothèque demuxer tierce partie, sinon utilisez RKADK_PLAYER_SetDataSource.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SetDataParam(RKADK_MW_PTR pPlayer, RKADK_PLAYER_DATA_PARAM_S *pstDataParam);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| pstDataParam | Paramètres audio et vidéo du fichier à lire | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PLAYER_SetDataParam ne peut être appelée qu'après la création du lecteur.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SendVideoPacket

#### 7.2.5 RKADK_PLAYER_Prepare {#725-rkadk_player_prepare}

**Description**

Prêt à jouer.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Prepare(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PLAYER_Prepare ne peut être appelée qu'après la création du lecteur et le réglage du chemin de lecture.

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.6 RKADK_PLAYER_GetCurrentPosition {#726-rkadk_player_getcurrentposition}

**Description**

Obtenez la progression de lecture actuelle.

**Syntaxe**

```c
RKADK_S64 RKADK_PLAYER_GetCurrentPosition(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| Progression de la lecture, unité ms | Succès |
| -1 | Défaut |

**Exigence**

En-tête : rkadk_player.h

Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.7 RKADK_PLAYER_Play {#727-rkadk_player_play}

**Description**

Commencez à jouer.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Play(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PLAYER_Play ne peut être appelée qu'après avoir appelé RKADK_PLAYER_Prepare.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Stop

#### 7.2.8 RKADK_PLAYER_Stop {#728-rkadk_player_stop}

**Description**

Arrêtez la lecture et relâchez les ressources.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Stop(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Play

#### 7.2.9 RKADK_PLAYER_Pause {#729-rkadk_player_pause}

**Description**

Pas de lecture.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Pause(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Play

#### 7.2.10 RKADK_PLAYER_Seek {#7210-rkadk_player_seek}

**Description**

Cherche.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Seek(RKADK_MW_PTR pPlayer, RKADK_S64 s64TimeInMs);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| s64TimeInMs | Rechercher la durée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_PLAYER_Seek ne peut être appelée qu'après avoir appelé RKADK_PLAYER_Play.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_Play

#### 7.2.11 RKADK_PLAYER_GetPlayStatus {#7211-rkadk_player_getplaystatus}

**Description**

Obtenez l'état de lecture actuel.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_GetPlayStatus(RKADK_MW_PTR pPlayer, RKADK_PLAYER_STATE_E *penState);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| penState | État de lecture actuel | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.12 RKADK_PLAYER_GetDuration {#7212-rkadk_player_getduration}

**Description**

Obtenez la durée du fichier en cours de lecture.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_GetDuration(RKADK_MW_PTR pPlayer, RKADK_U32 *pDuration);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| pDuration | La durée du fichier en cours de lecture, unité est ms | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Aucun

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.13 RKADK_PLAYER_Snapshot {#7213-rkadk_player_snapshot}

**Description**

Capture d'écran du lecteur, l'appel de cette interface encodera l'image actuellement affichée dans les données JPEG. L'application peut obtenir les données JPEG générées en enregistrant le callback RKADK_PPLAYER_SNAPSHOT_RECV_FN.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_Snapshot(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_player_test

**Voir aussi**

Aucun

#### 7.2.14 RKADK_PLAYER_SendAudioPacket {#7214-rkadk_player_sendaudiopacket}

**Description**

Lorsque Player permet la bibliothèque demuxer tierce partie, cette interface est utilisée pour envoyer des données audio décapsulées au Player pour décoder et lire.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SendAudioPacket(RKADK_MW_PTR pPlayer, RKADK_PLAYER_PACKET *pstPacket);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| pstPacket | paquet envoyé | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Avant d'utiliser cette interface, vous devez appeler RKADK_PLAYER_SetDataParam pour définir les paramètres audio et vidéo.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_SendVideoPacket RKADK_PLAYER_SetDataParam

#### 7.2.15 RKADK_PLAYER_SendVideoPacket {#7215-rkadk_player_sendvideopacket}

**Description**

Lorsque Player permet la bibliothèque demuxer tierce partie, cette interface est utilisée pour envoyer des données vidéo décapulées au Player pour décoder et lire.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SendVideoPacket(RKADK_MW_PTR pPlayer, RKADK_PLAYER_PACKET *pstPacket);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| pstPacket | paquet envoyé | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Avis**

Avant d'utiliser cette interface, vous devez appeler RKADK_PLAYER_SetDataParam pour définir les paramètres audio et vidéo.

**Exemple**

rkadk_player_test

**Voir aussi**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SetDataParam

#### 7.2.16 RKADK_PLAYER_GetSendFrameNum {#7216-rkadk_player_getsendframenum}

**Description**

Récupérer le nombre de cadres qui ont été décodés avec succès.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_GetSendFrameNum(RKADK_MW_PTR pPlayer);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |

**Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| Nombre de cadres | Succès |
| -1 | Défaut |

**Exigences**

En-tête : rkadk_player.h

Fichier de bibliothèque : librkadk.so Note Le nombre sera réinitialisé après Pause/Stop.

**Exemple**

rkadk_player_test

** Sujets connexes**

Aucun

#### 7.2.17 RKADK_PLAYER_SetVdecWaterline {#7217-rkadk_player_setvdecwaterline}

**Description**

Réglez la ligne d'eau VDEC.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SetVdecWaterline(RKADK_MW_PTR pPlayer, RKADK_U32 u32VdecWaterline);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Entrée |
| u32VdecFonctionnement | Valeur des lignes d'eau | Entrée |

**Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

Fichier en-tête : rkadk_player.h Fichier bibliothèque : librkadk.so Note Après avoir défini la ligne d'eau VDEC, la lecture ne débutera que lorsque le tampon VDEC atteindra la valeur de la ligne d'eau.

**Exemple**

rkadk_player_test

** Sujets connexes**

Aucun

#### 7.2.18 RKADK_PLAYER_SetAoVolume {#7218-rkadk_player_setaovolume}

**Description**

Réglez le volume de lecture.

**Syntaxe**

```c
RKADK_S32 RKADK_PLAYER_SetAoVolume(RKADK_MW_PTR pPlayer, RKADK_S32 s32Volume);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pPlayer | Pointeur du joueur | Sortie |
| s32Volume | Valeur | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_player.h Fichier bibliothèque : librkadk.so

**Notes**

Aucun

**Exemple**

rkadk_player_test

** Sujets connexes**

Aucun

### 7.3 Type de données {#73-type-of-data}

Le module de lecture fournit principalement les types de données suivants: RKADK_PLAYER_EVENT_E: Type de dénombrement des événements de lecture RKADK_PLAYER_EVENT_FN: Pointeur de fonction de callback des événements de lecture

RKADK_PLAYER_CFG_S: Structure de l'attribut lecteur RKADK_VO_FORMAT_E: Type de dénombrement au format pixel d'image RKADK_VO_INTF_TYPE_E: Type de recensement à l'interface d'affichage RKADK_PLAYER_FRAME_INFO_S: Structure de l'information d'image RKADK_PLAYER_STATE_E: Type de dénombrement à l'état de lecture RKADK_PLAYER_DATA_PARAM_S: Structure des paramètres audio et vidéo RKADK_PLAYER_PACKET: Structure du paquet de données de lecteur RKADK_PLAYER_RTSP_CFG_S: Structure de l'attribut RTSP RKADK_PLAYER_VDEC_CFG_S: Structure des attributs VDEC RKADK_PLAYER_SNAPSHOT_CFG_S: Structure des attributs de capture d'écran RKADK_PLAYER_SNAPSHOT_S: Structure des données de capture d'écran RKADK_PPLAYER_SNAPSHOT_RECV_FN: Pointeur de la fonction callback des données de capture d'écran

#### 7.3.1 RKADK_PLAYER_EVENT_E {#731-rkadk_player_event_e}

**Description**

Définit le type de dénombrement d'événement de lecture.

**Définition**

```text
typedef enum {
  RKADK_PLAYER_EVENT_STATE_CHANGED = 0x0,
  RKADK_PLAYER_EVENT_PREPARED,
  RKADK_PLAYER_EVENT_PLAY,
  RKADK_PLAYER_EVENT_PAUSED,
  RKADK_PLAYER_EVENT_STOPPED,
  RKADK_PLAYER_EVENT_EOF,
  RKADK_PLAYER_EVENT_SOF,
  RKADK_PLAYER_EVENT_SEEK_END,
  RKADK_PLAYER_EVENT_ERROR,
  RKADK_PLAYER_EVENT_BUTT
} RKADK_PLAYER_EVENT_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_PLAYER_EVENT_STATE_CHANGED | Changement de statut (Réservé) |
| RKADK_PLAYER_EVENT_PREPARED | Le document préparé est terminé |
| RKADK_PLAYER_EVENT_PLAY | Commencez à jouer |
| RKADK_PLAYER_EVENT_PAUSED | Lecture en pause (Réservée) |
| RKADK_PLAYER_EVENT_STOPPED | Arrête de jouer |
| RKADK_PLAYER_EVENT_EOF | Fin de la lecture |
| RKADK_PLAYER_EVENT_SOF | Réservé |
| RKADK_PLAYER_EVENT_SEEK_END | La recherche est terminée (réservée) |

**Types de données et interfaces connexes**

RKADK_PLAYER_EVENT_FN

#### 7.3.2 RKADK_PLAYER_EVENT_FN {#732-rkadk_player_event_fn}

**Description**

Définir le pointeur de la fonction callback de l'événement de lecture.

**Définition**

```text
typedef RKADK_VOID (*RKADK_PLAYER_EVENT_FN)(RKADK_MW_PTR pPlayer, RKADK_PLAYER_EVENT_E
enEvent, RKADK_VOID *pData);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pPlayer | Pointeur du joueur |
| enEvent | type d'événement |
| pData | Paramètres liés à l'événement |

**Types de données et interfaces connexes**

RKADK_PLAYER_EVENT_E RKADK_PLAYER_CFG_S

#### 7.3.3 RKADK_PLAYER_CFG_S {#733-rkadk_player_cfg_s}

**Description**

Définir la structure de l'attribut du lecteur.

**Définition**

```text
typedef struct {
  RKADK_BOOL bEnableVideo;
  RKADK_BOOL bEnableAudio;
  RKADK_BOOL bEnableThirdDemuxer;
  RKADK_PLAYER_FRAME_INFO_S stFrmInfo;
  RKADK_PLAYER_RTSP_CFG_S stRtspCfg;
  RKADK_PLAYER_VDEC_CFG_S stVdecCfg;
  RKADK_PLAYER_SNAPSHOT_CFG_S stSnapshotCfg;
  RKADK_BOOL bEnableBlackBackground;
  RKADK_PLAYER_EVENT_FN pfnPlayerCallback;
} RKADK_PLAYER_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bEnableVideo | Activer la lecture vidéo |
| bEnableAudio | Activer la lecture audio |
| bEnableThirdDemuxer | Activer la bibliothèque demuxer de tiers |
| pfnPlayerCallback | Pointeur de la fonction callback de l'événement joueur |
| stFrmInfo | Définir l'information d'image |
| stRtspCfg | attribut RTSP |
| stVdecCfg | attribut VDEC |
| stSnapshotCfg | Attribut de capture d'écran |
| bEnableBlackBackground | Indique si l'écran devient noir après avoir joué |

**Types de données et interfaces connexes**

RKADK_PLAYER_EVENT_FN RKADK_PLAYER_FRAME_INFO_S RKADK_PLAYER_RTSP_CFG_S RKADK_PLAYER_VDEC_CFG_S RKADK_PLAYER_SNAPSHOT_CFG_S RKADK_PLAYER_Create

#### 7.3.4 RKADK_VO_FORMAT_E {#734-rkadk_vo_format_e}

**Description**

Définit le type de dénombrement au format pixel de l'image.

**Définition**

```text
typedef enum {
  VO_FORMAT_ARGB8888 = 0,
  VO_FORMAT_ABGR8888,
  VO_FORMAT_RGB888,
  VO_FORMAT_BGR888,
  VO_FORMAT_ARGB1555,
  VO_FORMAT_ABGR1555,
  VO_FORMAT_RGB565,
  VO_FORMAT_RGB444,
  VO_FORMAT_NV12,
  VO_FORMAT_NV21
} RKADK_VO_FORMAT_E;
```

**Types de données et interfaces connexes**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.5 RKADK_VO_INTF_TYPE_E {#735-rkadk_vo_intf_type_e}

**Description**

Définit le type de dénombrement de l'interface d'affichage.

**Définition**

```text
typedef enum {
  DISPLAY_TYPE_HDMI = 0,
  DISPLAY_TYPE_EDP,
  DISPLAY_TYPE_VGA,
  DISPLAY_TYPE_DP,
  DISPLAY_TYPE_HDMI_EDP,
  DISPLAY_TYPE_MIPI,
  DISPLAY_TYPE_DEFAULT,
} RKADK_VO_INTF_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| DISPLAY_TYPE_HDMI | L'interface d'affichage est HDMI |
| DISPLAY_TYPE_EDP | L'interface d'affichage est EDP |
| DISPLAY_TYPE_VGA | L'interface d'affichage est VGA |
| DISPLAY_TYPE_MIPI | L'interface d'affichage est MIPI |
| DISPLAY_TYPE_DP | L'interface d'affichage est DP |
| DISPLAY_TYPE_HDMI_EDP | L'interface d'affichage est HDMI \ - |
| DISPLAY_TYPE_DEFAULT | Détection interne, interface d'affichage est le matériel connecté réel |

**Types de données et interfaces connexes**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.6 RKADK_VO_SPLICE_MODE_E {#736-rkadk_vo_splice_mode_e}

**Description**

Définit le type de dénombrement de la méthode d'épissage des couches.

**Définition**

```text
typedef enum {
  SPLICE_MODE_RGA = 0,
  SPLICE_MODE_GPU,
  SPLICE_MODE_BYPASS
} RKADK_VO_INTF_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| SPLICE_MODE_RGA | RGA épissage |
| SPLICE_MODE_GPU | Épissage GPU |
| SPLICE_MODE_BYPASS | BYPASSE, pas d'épissage |

**Types de données et interfaces connexes**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.7 RKADK_PLAYER_FRAME_INFO_S {#737-rkadk_player_frame_info_s}

**Description**

Définir la structure d'information de l'image.

**Définition**

```text
typedef struct {
  RKADK_U32 u32FrmInfoX;
  RKADK_U32 u32FrmInfoY;
  RKADK_U32 u32DispWidth;
  RKADK_U32 u32DispHeight;
  RKADK_U32 u32ImgWidth;
  RKADK_U32 u32ImgHeight;
  RKADK_U32 u32VoLay;
  RKADK_U32 u32VoDev;
  RKADK_U32 u32VoChn;
  RKADK_U32 u32BorderColor;
  RKADK_U32 u32BorderTopWidth;
  RKADK_U32 u32BorderBottomWidth;
  RKADK_U32 u32BorderLeftWidth;
  RKADK_U32 u32BorderRightWidth;
  RKADK_BOOL bMirror;
  RKADK_BOOL bFlip;
  RKADK_U32 u32Rotation; //0: 0, 1: 90, 2: 180, 3: 270
  RKADK_VO_FORMAT_E u32VoFormat;
  RKADK_VO_INTF_TYPE_E u32EnIntfType;
  RKADK_VO_INTF_SYNC_E enIntfSync;
  RKADK_VO_SYNC_INFO_S stSyncInfo;
  RKADK_VO_SPLICE_MODE_E enVoSpliceMode;
} RKADK_PLAYER_FRAMEINFO_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32FrmInfoX | La coordonnée x de la zone d'affichage du calque |
| u32FrmInfoY | La coordonnée y de la zone d'affichage du calque |
| u32DispWidth | La largeur de la zone d'affichage des calques |
| u32Hauteur de l'offre | La hauteur de la zone d'affichage des couches |
| u32mgLargeur | Largeur de l'image du calque |
| u32mgHauteur | Hauteur de l'image du calque |
| u32VoLay | Numéro de couche vidéo sortie vidéo |
| u32VoDev | Afficher le numéro de périphérique de sortie |
| UC2VChn | Numéro de canal de sortie vidéo, plage de valeurs : [0, VO_MAX_CHN_NUM(128)] |
| u32Couleur de la frontière | attribut de bordure du canal de sortie vidéo: couleur (Réservé) |
| u32TopWidth de la frontière | attribut de bordure du canal de sortie vidéo: largeur de bordure supérieure (Réservé) |
| u32BorderBottomWidth | attribut de bordure du canal de sortie vidéo: largeur de bordure inférieure (Réservé) |
| u32CorderLeftWidth | attribut de bordure de canal de sortie vidéo: largeur de bordure gauche (Réservé) |
| u32Largeur de droite de la frontière | attribut de bordure du canal de sortie vidéo: largeur de la bordure droite (Réservé) |
| bMirror | Activer le miroir |
| bFlip | Activer le flip |
| u32Rotation | Rotation, valeurs: [0: 0, 1: 90, 2: 180, 3: 270] |
| u32VoFormat | Définir le format de pixel d'image |
| Type d'entrée u32 | Affichage du type d'interface |
| enIntfSync | Mode de synchronisation de l'interface d'écran |
| stSyncInfo | Structure de l'attribut écran |
| enVoSpliceMode | Mode couche de tranche |

**Avis**

Pour les attributs détaillés liés à la sortie vidéo, veuillez vous référer au chapitre VO du document Rockit Rockchip_Developer_Guide_MPI.pdf.

**Types de données et interfaces connexes**

RKADK_VO_FORMAT_E RKADK_VO_INTF_TYPE_E RKADK_VO_SPLICE_MODE_E

RKADK_PLAYER_Create

#### 7.3.8 RKADK_PLAYER_STATE_E {#738-rkadk_player_state_e}

**Description**

Définit le type de dénombrement de statut de lecture.

**Définition**

```text
typedef enum {
  RKADK_PLAYER_STATE_IDLE = 0, /* The player state before init */
  RKADK_PLAYER_STATE_INIT,     /* The player is in the initial state. It changes
                                  to the initial state after being SetDataSource */
  RKADK_PLAYER_STATE_PREPARED, /* The player is in the prepared state */
  RKADK_PLAYER_STATE_PLAY,     /* The player is in the playing state */
  RKADK_PLAYER_STATE_TPLAY,    /* The player is in the trick playing state, Reserved */
  RKADK_PLAYER_STATE_PAUSE,    /* The player is in the pause state */
  RKADK_PLAYER_STATE_ERR,      /* The player is in the err state */
  RKADK_PLAYER_STATE_BUTT
} RKADK_PLAYER_STATE_E;
```

**Types de données et interfaces connexes**

RKADK_PLAYER_GetPlayStatus

#### 7.3.9 RKADK_PLAYER_SNAPSHOT_S {#739-rkadk_player_snapshot_s}

**Description**

Définir la structure des données de capture d'écran.

**Définition**

```text
typedef struct {
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32DataLen;
  RKADK_U8 *pu8DataBuf;
} RKADK_PLAYER_SNAPSHOT_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32Largeur | La largeur de la capture d'écran |
| u32Hauteur | La hauteur de la capture d'écran |
| u32DataLen | La longueur des données de la capture d'écran |
| pu8DataBuf | Le pointeur de données de la capture d'écran |

**Types de données et interfaces connexes**

RKADK_PPLAYER_SNAPSHOT_RECV_FN

#### 7.3.10 RKADK_PPLAYER_SNAPSHOT_RECV_FN {#7310-rkadk_pplayer_snapshot_recv_fn}

**Description**

Définit le pointeur de la fonction callback de la capture d'écran.

**Définition**

```text
typedef void (*RKADK_PPLAYER_SNAPSHOT_RECV_FN)(RKADK_PLAYER_SNAPSHOT_S *pstData);
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pstData | Le pointeur de données de la capture d'écran |

**Types de données et interfaces connexes**

RKADK_PLAYER_SNAPSHOT_S RKADK_PLAYER_SNAPSHOT_CFG_S

#### 7.3.11 RKADK_PLAYER_SNAPSHOT_CFG_S {#7311-rkadk_player_snapshot_cfg_s}

**Description**

Définir la structure de l'attribut screenshot.

**Définition**

```text
typedef struct {
  RKADK_U32 u32VencChn;
  RKADK_U32 u32MaxWidth;    //Support snapshot max width, default 4096
  RKADK_U32 u32MaxHeight;   //Support snapshot max height, default 4096
  RKADK_PPLAYER_SNAPSHOT_RECV_FN pfnDataCallback;
} RKADK_PLAYER_SNAPSHOT_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| Les données sont disponibles sur le site web de l'Agence. | Chaîne d'encodage JPEG |
| u32MaxWidth | Largeur maximale de la capture d'écran, par défaut 4096 |
| u32Hauteur max | Hauteur maximale de la capture d'écran, par défaut 4096 |
| pfnDataCallback | Pointeur de callback de données de capture d'écran |

**Types de données et interfaces connexes**

RKADK_PPLAYER_SNAPSHOT_RECV_FN RKADK_PLAYER_CFG_S

#### 7.3.12 RKADK_PLAYER_VDEC_CFG_S {#7312-rkadk_player_vdec_cfg_s}

**Description**

Définir la structure des attributs VDEC.

**Définition**

```text
typedef struct {
  RKADK_U32 u32FrameBufCnt; //frame buffer cnt(output), default: 3
  RKADK_U32 u32StreamBufCnt; //stream buffer cnt(input), default: 3
} RKADK_PLAYER_VDEC_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32FrameBufCnt | Nombre de tampons de sortie, il est 3 par défaut |
| u32StreamBufCnt | Nombre de tampons d'entrée, il est 3 par défaut |

**Types de données et interfaces connexes**

RKADK_PLAYER_CFG_S

#### 7.3.13 RKADK_PLAYER_RTSP_CFG_S {#7313-rkadk_player_rtsp_cfg_s}

**Description**

Définir la structure des attributs RTSP.

**Définition**

```text
typedef struct {
  const char *transport; //udp or tcp, default: udp
  RKADK_U32 u32IoTimeout; //timeout (in microseconds) of socket I/O operations
} RKADK_PLAYER_RTSP_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| et les transports | Protocole de transport, c'est UDP par défaut |
| U32IDélai | Durée de l'opération de sortie d'entrée/sortie de la prise, unité est ms, ce n'est pas une sortie par défaut |

**Types de données et interfaces connexes**

RKADK_PLAYER_CFG_S

#### 7.3.14 RKADK_PLAYER_PACKET {#7314-rkadk_player_packet}

**Description**

Définir la structure du paquet de données et activer l'utilisation de la bibliothèque demuxer tierce partie.

**Définition**

```text
typedef struct {
  bool bEofFlag;
  RKADK_S8 *s8PacketData;
  RKADK_S32 s32PacketSize;
  RKADK_U32 u32Seq;
  RKADK_S64 s64Pts;

  //if bypass, must set pFreeCB;
  bool bBypass;
  RKADK_MPI_MB_FREE_CB pFreeCB;
} RKADK_PLAYER_PACKET;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bEofFlag | Indique si c'est le dernier cadre de données |
| s8PacketData | Pointeur de données |
| s32PacketTaille | Longueur des données |
| u32Seq | Numéro de série |
| s64Pts | Timbre |
| bBypass | Méthode de transmission des données, true: pass-through, false: copie secondaire |
| pFreeCB | Le s8PacketData publie le pointeur de fonction, il doit être défini lorsque bBypass est vrai |

**Types de données et interfaces connexes**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SendVideoPacket

#### 7.3.15 RKADK_PLAYER_DATA_PARAM_S {#7315-rkadk_player_data_param_s}

**Description**

Définissez la structure des paramètres audio et vidéo, il peut être utilisé lors de l'activation de la bibliothèque demuxer tierce partie.

**Définition**

```text
typedef struct {
  const RKADK_CHAR *pFilePath;
  RKADK_BOOL bIsRtsp;
  RKADK_BOOL bVideoExist;
  RKADK_BOOL bAudioExist;

  //video param
  RKADK_CODEC_TYPE_E enVCodecType;
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_FORMAT_E enPixFmt; //output pixel format
  RKADK_U32 u32FrameRate;

  //audio param
  RKADK_CODEC_TYPE_E enACodecType;
  RKADK_S32 u32BitWidth;
  RKADK_S32 u32SampleRate;
  RKADK_S32 u32Channel;
} RKADK_PLAYER_DATA_PARAM_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| pFilePath | Le chemin du fichier à lire |
| bIsRtsp | Indique s'il s'agit d'un flux réseau RTSP |
| bVideoExist | S'il y a un flux vidéo dans le fichier à lire |
| bAudioExist | Indique s'il y a un flux audio dans le fichier à lire |
| enVCodecType | Format de décodage du flux vidéo |
| u32Largeur | Largeur du flux vidéo |
| u32Hauteur | Flux vidéo élevé |
| u32Taux de risque | Taux d'images du flux vidéo |
| enACodecType | Format de décodage du flux audio |
| u32BitWidth | Largeur du flux audio |
| u32Semple-Tate | Taux d'échantillonnage du flux audio |
| u32Channel | Nombre de canaux audio |

**Types de données et interfaces connexes**

RKADK_PLAYER_SetDataParam

## 8. Diffusion en direct {#8-live-streaming}

### 8.1 Aperçu général {#81-overview}

Fournit des services de base en streaming en direct RTSP standard; fournit des services de streaming en direct RTMP. RTSP et RTMP ne prennent pas en charge le démarrage en même temps.

### 8.2 Référence de l'API {#82-api-reference}

#### 8.2.1 RTSP {#821-rtsp}

##### 8.2.1.1 RKADK_RTSP_Init {#8211-rkadk_rtsp_init}

**Description**

Initialiser le module RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_Init(RKADK_U32 u32CamId, RKADK_U32 port, const char *path, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| port | Numéro de port | Entrée |
| chemin | RTadresse du réseau | Entrée |
| ppHandle | Poignée RTSP créée | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h

Fichier bibliothèque : librkadk.so

**Avis**

Appelez RKADK_RTSP_Start après RKADK_RTSP_Init pour démarrer le streaming en direct de RTSP.

**Exemple**

rkadk_rtsp_test

**Voir aussi**

RKADK_RTSP_DeInit

##### 8.2.1.2 RKADK_RTSP_DeInit {#8212-rkadk_rtsp_deinit}

**Description**

Désinitialisez le module RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_DeInit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTSP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_rtsp_test

**Voir aussi**

RKADK_RTSP_Init

##### 8.2.1.3 RKADK_RTSP_Start {#8213-rkadk_rtsp_start}

**Description**

Démarrez le streaming en direct RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_Start(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTSP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h Fichier bibliothèque : librkadk.so

**Avis**

Appelez cette interface après RKADK_RTSP_Init.

**Exemple**

rkadk_rtsp_test

**Voir aussi**

RKADK_RTSP_Stop

##### 8.2.1.4 RKADK_RTSP_Stop {#8214-rkadk_rtsp_stop}

**Description**

Arrêtez le streaming en direct de RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_Stop(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTSP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_rtsp_test

**Voir aussi**

RKADK_RTSP_Start

##### 8.2.1.5 RKADK_RTSP_VideoReset {#8215-rkadk_rtsp_videoreset}

**Description**

Reconfigurez le streaming en direct RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_VideoReset(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTSP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h

Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RTSP_VideoReset ne peut être utilisée qu'après RKADK_RTSP_Init. Lors du changement de résolution, de fréquence d'image, de débit binaire, de type encodant ou d'enregistrement, réinitialisez les paramètres du module Live dans le fichier ini en utilisant l'API RKADK_PARAM_SetCamParam. RV1126/RV1109 et RK3576 ne prennent pas en charge le changement dynamique de résolution et le type d'encodage. Vous devez d'abord utiliser RKADK_RTSP_DeInit, puis configurer la nouvelle résolution ou le type d'encodage, et enfin RKADK_RTSP_Init à nouveau. Si Live et d'autres modules partagent le canal VI, la résolution des modules Live et multiplexing doivent être commutées simultanément pour éviter les erreurs de résolution VI et VENC.

#### 8.2.2 RTMP {#822-rtmp}

##### 8.2.2.1 RKADK_RTMP_Init {#8221-rkadk_rtmp_init}

**Description**

Initialiser le module RTMP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTMP_Init(RKADK_U32 u32CamId, const char *path, RKADK_MW_PTR *ppHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| chemin | RT adresse du programme | Entrée |
| ppHandle | Poignée RTMP créée | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtmp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_rtmp_test

**Voir aussi**

RKADK_RTMP_DeInit

##### 8.2.2.2 RKADK_RTMP_DeInit {#8222-rkadk_rtmp_deinit}

**Description**

Déinitialisez le module RTMP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTMP_DeInit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTMP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtmp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_rtmp_test

**Voir aussi**

RKADK_RTMP_Init

##### 8.2.2.3 RKADK_RTSP_VideoReset {#8223-rkadk_rtsp_videoreset}

**Description**

Reconfigurez le streaming en direct RTSP.

**Syntaxe**

```c
RKADK_S32 RKADK_RTSP_VideoReset(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Poignée RTSP créée | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_rtsp.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_RTMP_VideoReset ne peut être utilisée qu'après RKADK_RTMP_Init. Lors du changement de résolution, de fréquence d'image, de débit binaire, de type encodant ou d'enregistrement, réinitialisez les paramètres du module Live dans le fichier ini en utilisant l'API RKADK_PARAM_SetCamParam. RV1126/RV1109 et RK3576 ne prennent pas en charge le changement dynamique de résolution et le type d'encodage. Vous devez d'abord utiliser RKADK_RTMP_DeInit, puis configurer la nouvelle résolution ou le type d'encodage, et enfin RKADK_RTMP_Init à nouveau. Si Live et d'autres modules partagent le canal VI, la résolution des modules Live et multiplexing doivent être commutées simultanément pour éviter les erreurs de résolution VI et VENC.

## 9. Stockage {#9-storage}

### 9.1 Aperçu général {#91-overview}

Fournit des fonctions de stockage de base, comprenant actuellement les fonctions suivantes : Détection, stockage, acquisition, gestion Capacité de l'appareil et requête d'état Supprime automatiquement les fichiers Format

### 9.2 Référence API {#92-api-reference}

#### 9.2.1 RKADK_STORAGE_Init {#921-rkadk_storage_init}

**Description**

Initialisation du module de stockage.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_Init(RKADK_MW_PTR *ppHandle, RKADK_STR_DEV_ATTR *pstDevAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| ppHandle | Poignée de module de stockage créée | Sortie |
| pstDevAttr | Pointeur d'attribut de périphérique monté | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

L'initialisation répétée n'est pas prise en charge. Si RKADK_STR_DEV_ATTR passe en NULL, les attributs par défaut sont utilisés. Les attributs par défaut sont : 2 dossiers, nommés video_front et video_back, triés par nom de fichier, seuil de suppression automatique 500 ~ 1000M, limitent le nombre de fichiers non utilisés, avec le rapport de 50%.

**Exemple**

rkadk_storage_test

**Voir aussi**

RKADK_STORAGE_Deinit

#### 9.2.2 RKADK_STORAGE_Deinit {#922-rkadk_storage_deinit}

**Description**

Déinitialisation du module de stockage.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_Deinit(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de poignée de module de stockage | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

La déinitialisation répétée n'est pas prise en charge.

**Exemple**

rkadk_storage_test

**Voir aussi**

RKADK_STORAGE_Init

#### 9.2.3 RKADK_STORAGE_GetDevAttr {#923-rkadk_storage_getdevattr}

**Description**

Obtenez l'attribut de périphérique monté.

**Syntaxe**

```c
RKADK_STR_DEV_ATTR RKADK_STORAGE_GetDevAttr(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de poignée de module de stockage | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| RKADK_STR_DEV_ATTR | Structure de l'attribut de périphérique monté |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_STORAGE_GetDevAttr ne peut être utilisée qu'après initialisation du module de stockage.

**Exemple**

Aucun

**Voir aussi**

Aucun

#### 9.2.4 RKADK_STORAGE_GetMountStatus {#924-rkadk_storage_getmountstatus}

**Description**

Obtenez l'état de montage du dispositif.

**Syntaxe**

```c
RKADK_MOUNT_STATUS RKADK_STORAGE_GetMountStatus(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de poignée de module de stockage | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| RKADK_MOUNT_STATUS | Type de dénombrement du statut de montage |

**Exigence**

En-tête : rkadk_storage.h

Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_storage_test

**Voir aussi**

Aucun

#### 9.2.5 RKADK_STORAGE_GetCapacity {#925-rkadk_storage_getcapacity}

**Description**

Obtenez la capacité de l'appareil.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_GetCapacity(RKADK_MW_PTR *ppHandle, RKADK_S32 *totalSize, RKADK_S32 *freeSize);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| ppHandle | Poignée de module de stockage créée | Entrée/sortie |
| totalSize | Pointeur de capacité totale du dispositif | Sortie |
| freeSize | Pointeur de capacité restant | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_storage_test

**Voir aussi**

Aucun

#### 9.2.6 RKADK_STORAGE_GetFileList {#926-rkadk_storage_getfilelist}

**Description**

Obtenez une liste de fichiers.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_GetFileList(RKADK_FILE_LIST *list, RKADK_MW_PTR pHandle, RKADK_SORT_TYPE sort);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| liste | Pointeur de structure de la liste de fichiers | Entrée/sortie |
| PHandle | Pointeur de poignée de module de stockage | Entrée |
| Tri | Type de tri | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

Doit être utilisé avec RKADK_STORAGE_FreeFileList.

**Exemple**

rkadk_storage_test

**Voir aussi**

RKADK_STORAGE_FreeFileList

#### 9.2.7 RKADK_STORAGE_FreeFileList {#927-rkadk_storage_freefilelist}

**Description**

Liste des fichiers de publication.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_FreeFileList(RKADK_FILE_LIST *list);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| liste | pointeur de structure de la liste de fichiers | Entrée/sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

Doit être utilisé avec RKADK_STORAGE_GetFileList.

**Exemple**

rkadk_storage_test

**Voir aussi**

RKADK_STORAGE_GetFileList

#### 9.2.8 RKADK_STORAGE_GetFileNum {#928-rkadk_storage_getfilenum}

**Description**

Obtenez le nombre de fichiers.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_GetFileNum(RKADK_CHAR *fileListPath, RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| fileListPath | Pointeur de chemin de liste de fichiers | Entrée |
| PHandle | Pointeur de poignée de module de stockage | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| non négatif | Nombre de fichiers |
| -1 | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Exemple**

Aucun

**Voir aussi**

Aucun

#### 9.2.9 RKADK_STORAGE_GetDevPath {#929-rkadk_storage_getdevpath}

**Description**

Obtenez le chemin du dispositif monté.

**Syntaxe**

```c
RKADK_CHAR *RKADK_STORAGE_GetDevPath(RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de poignée de module de stockage | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| RKADK_CHAR * | Pointeur de chemin du périphérique de montage |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Avis**

L'interface RKADK_STORAGE_GetDevPath ne peut être utilisée qu'après initialisation du module de stockage.

**Exemple**

rkadk_storage_test

**Voir aussi**

Aucun

#### 9.2.10 RKADK_STORAGE_Format {#9210-rkadk_storage_format}

**Description**

Formatage du périphérique.

**Syntaxe**

```c
RKADK_S32 RKADK_STORAGE_Format(RKADK_MW_PTR pHandle, RKADK_CHAR *cFormat);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| PHandle | Pointeur de poignée de module de stockage | Entrée |
| cFormat | Type de système de fichiers | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_storage.h Fichier bibliothèque : librkadk.so

**Exemple**

Aucun

**Voir aussi**

Aucun

### 9.3 Type de données {#93-type-of-data}

Le module de stockage fournit principalement les types de données suivants: RKADK_MOUNT_STATUS: Mont status enumeration type RKADK_SORT_TYPE: Trier par type enumeration RKADK_SORT_CONDITION: Trier par état enumeration type

RKADK_STR_FOLDER_ATTR: Structure d'attribut de dossier RKADK_STR_DEV_ATTR: Structure d'attribut de périphérique RKADK_FILE_INFO: Structure d'information de fichier RKADK_FILE_LIST: Structure de liste de fichiers RKADK_FILE_LIST_ARRAY: Structure de groupe de liste de fichiers

#### 9.3.1 RKADK_MOUNT_STATUS {#931-rkadk_mount_status}

**Description**

Définit le type de dénombrement de l'état de montage.

**Définition**

```text
typedef enum {
  DISK_UNMOUNTED = 0,
  DISK_NOT_FORMATTED,
  DISK_FORMAT_ERR,
  DISK_SCANNING,
  DISK_MOUNTED,
  DISK_MOUNT_BUTT,
} RKADK_MOUNT_STATUS;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| DISK_UNMOUNTED | Le disque n'est pas monté |
| DISK_NOT_FORMATTED | Le disque n'est pas formaté |
| DISK_FORMAT_ERR | Erreur de format du disque |
| DISK_SCANNING | Le disque est en cours de numérisation |
| DISK_MOUNTED | Le disque est monté |

**Types de données et interfaces connexes**

RKADK_STORAGE_GetMountStatus

#### 9.3.2 RKADK_SORT_TYPE {#932-rkadk_sort_type}

**Description**

Définit le type de tri enum.

**Définition**

```text
typedef enum {
  LIST_ASCENDING = 0,
  LIST_DESCENDING,
  LIST_BUTT,
} RKADK_SORT_TYPE;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| LIST_ASCENDING | Trier la liste en ordre croissant |
| LIST_DESCENDING | Trier la liste par ordre décroissant |

**Types de données et interfaces connexes**

RKADK_STORAGE_GetFileList

#### 9.3.3 RKADK_SORT_CONDITION {#933-rkadk_sort_condition}

**Description**

Définit le type de dénombrement des conditions de tri.

**Définition**

```text
typedef enum {
  SORT_MODIFY_TIME = 0,
  SORT_FILE_NAME,
  SORT_BUTT,
} RKADK_SORT_CONDITION;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| SORT_MODIFY_TIME | La liste est triée par temps de modification du fichier |
| SORT_FILE_NAME | Liste triée par nom de fichier |

**Types de données et interfaces connexes**

RKADK_STR_FOLDER_ATTR

#### 9.3.4 RKADK_STR_FOLDER_ATTR {#934-rkadk_str_folder_attr}

**Description**

Définir la structure des attributs du dossier.

**Définition**

```text
typedef struct {
  RKADK_CHAR cFolderPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_SORT_CONDITION s32SortCond;
  RKADK_BOOL bNumLimit;
  RKADK_S32 s32Limit;
} RKADK_STR_FOLDER_ATTR;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| cFolderPath | Chemin du dossier |
| S32TBD | Conditions de tri |
| bNumLimit | Option : Indique s'il faut fixer la limite supérieure en fonction du nombre de fichiers |
| s32Limite | Capacité maximale du dossier (ratio/nombre) |

**Types de données et interfaces connexes**

RKADK_SORT_CONDITION RKADK_STR_DEV_ATTR

#### 9.3.5 RKADK_STR_DEV_ATTR {#935-rkadk_str_dev_attr}

**Description**

Définir la structure de l'attribut de périphérique.

**Définition**

```text
typedef struct {
  RKADK_CHAR cDevPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_CHAR cMountPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_S32 s32FreeSizeDelMin;
  RKADK_S32 s32FreeSizeDelMax;
  RKADK_S32 s32AutoDel;
  RKADK_S32 s32FolderNum;
  RKADK_CHAR cFormatId[RKADK_MAX_FORMAT_ID_LEN];
  RKADK_CHAR cVolume[RKADK_MAX_VOLUME_LEN];
  RKADK_S32 s32CheckFormatId;
  RKADK_STR_FOLDER_ATTR *pstFolderAttr;
} RKADK_STR_DEV_ATTR;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| cDevPath | Nom du périphérique (chemin de l'appareil) |
| cMountPath | Chemin de montage du périphérique |
| s32FreeSizeDelMin | Supprimer automatiquement la limite inférieure du seuil |
| s32FreeSizeDelMax | Supprimer automatiquement la limite supérieure du seuil |
| s32AutoDel | Option de suppression automatique |
| s32FolderNum | Nombre de dossiers |
| cFormatId | Numéro de format |
| cVolume | Étiquette de volume |
| s32CheckFormatild | Vérifiez si l'ID du format correspond |
| pstFolderAttr | Pointeur de structure des attributs du dossier |

**Types de données et interfaces connexes**

RKADK_STR_FOLDER_ATTR RKADK_STORAGE_Init RKADK_STORAGE_GetDevAttr

#### 9.3.6 RKADK_FILE_INFO {#936-rkadk_file_info}

**Description**

Définir la structure d'information du fichier.

**Définition**

```text
typedef struct {
  RKADK_CHAR filename[RKADK_MAX_FILE_PATH_LEN];
  off_t stSize;
  time_t stTime;
  void *thumb;
} RKADK_FILE_INFO;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| nom du fichier | Nom du fichier |
| stSize | Taille du fichier |
| stTime | Heure de modification du fichier |
| pouce | Pointeur de la vignette |

**Types de données et interfaces connexes**

RKADK_FILE_LIST

#### 9.3.7 RKADK_FILE_LIST {#937-rkadk_file_list}

**Description**

Définir la structure de la liste de fichiers.

**Définition**

```text
typedef struct {
  RKADK_CHAR path[RKADK_MAX_FILE_PATH_LEN];
  RKADK_S32 s32FileNum;
  RKADK_FILE_INFO *file;
} RKADK_FILE_LIST;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| chemin | Chemin de la liste des fichiers (dossier) |
| s32FileNum | Nombre de fichiers |
| fichier | Pointeur de structure d'information du fichier |

**Types de données et interfaces connexes**

RKADK_FILE_INFO RKADK_FILE_LIST_ARRAY

#### 9.3.8 RKADK_FILE_LIST_ARRAY {#938-rkadk_file_list_array}

**Description**

Définir la structure du groupe de liste de fichiers.

**Définition**

```text
typedef struct {
  RKADK_S32 s32ListNum;
  RKADK_FILE_LIST *list;
} RKADK_FILE_LIST_ARRAY;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| s32ListeNum | Nombre de listes de fichiers (dossiers) |
| liste | Pointeur de structure de la liste de fichiers |

**Types de données et interfaces connexes**

RKADK_FILE_LIST

## 10. Affichage {#10-display}

### 10.1 Aperçu général {#101-overview}

Fournit une fonction d'aperçu locale. Fournir la fonction d'affichage de l'épissage horizontal et vertical pour deux flux. Fournir une fonction d'affichage image dans image multi-caméra, en supportant le changement de contenu d'affichage entre l'écran principal et la zone image dans image. Fournit un aperçu local et des fonctions d'affichage image dans image de tiers H264/H265, supportant le changement de contenu d'affichage entre l'écran principal et la zone image dans image. Prend en charge jusqu'à deux canaux d'affichage de flux image-in-image (PIP).

### 10.2 Référence API {#102-api-reference}

#### 10.2.1 RKADK_DISP_Init {#1021-rkadk_disp_init}

**Description**

Initialiser le module d'aperçu local.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_Init(RKADK_U32 u32CamId);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_disp_test

**Voir aussi**

RKADK_DISP_DeInit

#### 10.2.2 RKADK_DISP_DeInit {#1022-rkadk_disp_deinit}

**Description**

Désinitialisez le module d'aperçu local.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_DeInit(RKADK_U32 u32CamId);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_disp.h

Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_disp_test

**Voir aussi**

RKADK_DISP_Init

#### 10.2.3 RKADK_DISP_SetAttr {#1023-rkadk_disp_setattr}

**Description**

Définir les propriétés d'aperçu.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_SetAttr(RKADK_U32 u32CamId, RKADK_DISP_ATTR_S *pstAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| pstAttr | attributs d'aperçu | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

#### 10.2.4 RKADK_DISP_InitEx {#1024-rkadk_disp_initex}

**Description**

Initialiser l'aperçu local et le sous-stream.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_InitEx(RKADK_DISP_CFG_S *pstAttr, RKADK_MW_PTR *ppHandle) ;
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstAttr | Pointeur vers les paramètres de configuration pour l'aperçu et le sous-stream | Entrée |
| ppHandle | Pointeur vers la tâche d'aperçu créée | Sortie |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Notes**

Lorsque le type de sous-stream est RKADK_STREAM_TYPE_DISP, les paramètres d'initialisation sont lus à partir d'ini.

**Exigences**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_disp_test

** Sujets connexes**

RKADK_DISP_DeInitEx

#### 10.2.5 RKADK_DISP_DeInitEx {#1025-rkadk_disp_deinitex}

**Description**

Désinitialisez l'aperçu local et le sous-stream.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_DeInitEx(RKADK_MW_PTR pHandle) ;
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Aperçu du pointeur de tâche | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_disp_test

** Sujets connexes**

RKADK_DISP_InitEx

#### 10.2.6 RKADK_DISP_SetAttrEx {#1026-rkadk_disp_setattrex}

**Description**

Définir les attributs de l'aperçu et du sous-stream.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_SetAttrEx(RKADK_DISP_ATTR_S *pstAttr, RKADK_MW_PTR pHandle);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstAttr | Attributs de l'aperçu et du sous-stream | Entrée |
| pHandle | Pointeur vers la tâche d'aperçu | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

#### 10.2.7 RKADK_DISP_SendVideoStream {#1027-rkadk_disp_sendvideostream}

**Description**

Lorsque vous activez l'affichage sous-stream, cette interface est utilisée pour envoyer des données sous-stream à VDEC.

**Syntaxe**

```c
RKADK_S32 RKADK_DISP_SendVideoStream(RKADK_MW_PTR pHandle, RKADK_U32 u32VdecChn, RKADK_DISP_DATA_S *pstData);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pHandle | Aperçu du pointeur de tâche | Entrée |
| UD2VdecChn | Chaîne VDEC | Entrée |
| pstData | Pointeur vers les données sous-stream | Entrée |

**Valeurs de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigences**

En-tête : rkadk_disp.h Fichier bibliothèque : librkadk.so

### 10.3 Type de données {#103-type-of-data}

Le module d'affichage offre principalement les types de données suivants : RKADK_DISP_SUB_STREAM_NUM : Nombre de sous-stream RKADK_DISP_CFG_S : Structure de configuration pour les paramètres de flux de prévisualisation et de sous-stream RKADK_DISP_STREAM_CFG_S : Structure de configuration pour les paramètres de flux de sous-stream RKADK_DISP_VDEC_CFG_S : Structure de configuration pour les paramètres VDEC du sous-stream RKADK_DISP_VO_CFG_S : Structure de configuration pour les paramètres VO du sous-stream RKADK_DISP_ATTR_S : Structure d'attribut pour l'aperçu et sous-stream RKADK_DISP_STREAM_ATTR_S: Structure des attributs pour le sous-stream RKADK_DISP_VDEC_ATTR_S: Structure des attributs pour les paramètres VDEC du sous-stream

RKADK_DISP_DATA_S: Structure des données pour le sous-stream

#### 10.3.1 RKADK_DISP_SUB_STREAM_NUM {#1031-rkadk_disp_sub_stream_num}

**Description**

Le nombre de sous-flux.

**Définition**

```text
#define RKADK_DISP_SUB_STREAM_NUM 2
```

#### 10.3.2 RKADK_DISP_CFG_S {#1032-rkadk_disp_cfg_s}

**Description**

Définit la structure pour configurer les paramètres de prévisualisation et de sous-stream.

**Définition**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_DISP_STREAM_CFG_S stSubStream[RKADK_DISP_SUB_STREAM_NUM];
} RKADK_DISP_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32CamId | ID de la caméra |
| stSubStream | Paramètres pour le sous-stream |

#### 10.3.3 RKADK_DISP_STREAM_CFG_S {#1033-rkadk_disp_stream_cfg_s}

**Description**

Définit la structure pour configurer les paramètres du sous-stream.

**Définition**

```text
typedef struct {
  RKADK_BOOL bEnable;                       /* enable subwindow */
  RKADK_S32 s32CamId;                       /* subwindow camera id, set to -1 when
RKADK_STREAM_TYPE_THIRD_STREAM */
  RKADK_STREAM_TYPE_E enStreamType;         /* subwindow stream type */
  RKADK_DISP_VO_CFG_S stVoCfg;              /* VO configuration read from ini when
RKADK_STREAM_TYPE_DISP */
  RKADK_DISP_VDEC_CFG_S stVdecCfg;          /* stream must set stVdecCfg when
RKADK_STREAM_TYPE_THIRD_STREAM */
} RKADK_DISP_STREAM_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bEnable | Indique s'il faut activer le sous-système |
| S32CamId | id de caméra sous-stream, réglé sur -1 lorsque le sous-stream est un flux tiers |
| enStreamType | Type de sous-système |
| stVoCfg | Paramètres de configuration VO sous-stream, les paramètres VO sont lus à partir d'ini lorsque le type de flux est RKADK_STREAM_TYPE_DISP |
| stVdecCfg | Paramètres de configuration VDEC sous-stream, les paramètres VDEC doivent être configurés lorsque le type de flux est RKADK_STREAM_TYPE_THIRD_STREAM |

#### 10.3.4 RKADK_DISP_VDEC_CFG_S {#1034-rkadk_disp_vdec_cfg_s}

**Description**

Définit la structure pour configurer les paramètres VDEC du sous-stream.

**Définition**

```text
typedef struct {
  RKADK_U32 u32VdecChn;
  RKADK_U32 u32SrcWidth;
  RKADK_U32 u32SrcHeight;
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32StreamBufCnt;                /* stream(input) buffer count, default: 8 */
  RKADK_U32 u32FrameBufCnt;                 /* frame(output) buffer count, default: 3 */
  RKADK_U32 u32FrameBufSize;                /* if not set, calculated internally */
  VIDEO_MODE_E u32DecodeMode;               /* decoding mode */
  VIDEO_OUTPUT_ORDER_E enOutputOrder;       /* frames output order */
} RKADK_DISP_VDEC_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| UD2VdecChn | Chaîne VDEC |
| u32SrcWidth | Largeur du sous-course |
| u32Hauteur du disque | Hauteur du sous-course |
| enCodecType | Type de codage du sous-système (H264/H265) |
| u32StreamBufCnt | Nombre de tampons d'entrée VDEC, par défaut est 8 |
| u32FrameBufCnt | Nombre de tampons de sortie VDEC, par défaut est 3 |
| Taille du format u32FrameBuf | Taille du tampon VDEC, si elle est réglée à 0, calculée en interne par VDEC |
| u32DécodeMode | Mode d'expédition des cours d'eau |
| enOutputOrder | Ordre de sortie décodage, pour les flux avec cadres B, réglé sur ordre affichage, autrement défini sur ordre décodage |

#### 10.3.5 RKADK_DISP_VO_CFG_S {#1035-rkadk_disp_vo_cfg_s}

**Description**

Définit la structure pour configurer les paramètres VO du sous-stream.

**Définition**

```text
typedef struct {
  RKADK_U32 u32VoChn;
  RKADK_RECT_S stVoRect;
  RKADK_U32 rotation;     /* Range:[0,3], 0:0, 1:90, 2:180, 3:270 */
} RKADK_DISP_VO_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| UC2VChn | Chaîne VO |
| stVoRect | Zone d'affichage de sortie sous-stream |
| rotation | Sous-stream tourné |

#### 10.3.6 RKADK_DISP_ATTR_S {#1036-rkadk_disp_attr_s}

**Description**

Définir la structure de l'attribut aperçu et sous-stream.

**Définition**

```text
typedef struct {
  RKADK_RECT_S stVpssCropRect;
  RKADK_RECT_S stVoRect;
  RKADK_S32 s32Priority;  /* Overlay priority, higher value, higher priority, -1 is not
change */
  RKADK_DISP_STREAM_ATTR_S stSubStreamAttr[RKADK_DISP_SUB_STREAM_NUM];
} RKADK_DISP_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| stVpssCropRect | Zone d'affichage des entrées |
| stVoRect | Espace d'affichage de sortie |
| s32Priorité | Priorité de canal vo, plus la valeur est grande, plus la priorité est élevée, -1 signifie pas défini (utiliser la priorité par défaut) |
| stSubStreamAttr | Attributs sous-stream |

#### 10.3.7 RKADK_DISP_STREAM_ATTR_S {#1037-rkadk_disp_stream_attr_s}

**Description**

Définit la structure des attributs du sous-stream.

**Définition**

```text
typedef struct {
  RKADK_RECT_S stVpssCropRect;
  RKADK_RECT_S stVoRect;
  RKADK_S32 s32Priority;  /* Overlay priority, higher value, higher priority, -1 is not
change */
  RKADK_DISP_VDEC_ATTR_S stVdecAttr;
} RKADK_DISP_STREAM_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| stVpssCropRect | La zone d'affichage d'entrée pour le sous-stream, seulement en vigueur lorsque le type de flux est RKADK_STREAM_TYPE_DISP |
| stVoRect | La zone d'affichage de sortie pour le sous-stream |
| s32Priorité | La priorité du canal vo, plus la valeur est grande, plus la priorité est élevée, -1 signifie pas défini (utiliser la priorité par défaut) |
| stVdecAttr | Les attributs VDEC pour le sous-stream, seulement en vigueur lorsque le type de flux est RKADK_STREAM_TYPE_THIRD_STREAM |

#### 10.3.8 RKADK_DISP_VDEC_ATTR_S {#1038-rkadk_disp_vdec_attr_s}

**Description**

Définit la structure d'attribut VDEC pour le sous-stream.

**Définition**

```text
typedef struct {
  RKADK_U32 u32SrcWidth;
  RKADK_U32 u32SrcHeight;
  RKADK_CODEC_TYPE_E enCodecType; // RKADK_CODEC_TYPE_BUTT is not change
} RKADK_DISP_VDEC_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32SrcWidth | Largeur du sous-course |
| u32Hauteur du disque | Hauteur du sous-course |
| enCodecType | Type de codage du sous-système (H264/H265) |

#### 10.3.9 RKADK_DISP_DATA_S {#1039-rkadk_disp_data_s}

**Description**

Définit la structure des données pour le sous-stream.

**Définition**

```text
typedef struct {
  bool bEofFlag;
  char *data;
  RKADK_U32 u32Len;
  RKADK_U64 u64Pts;
  RKADK_U32 u32Seq;
  bool bBypass;             /* if bypass, must set pFreeCB; */
  RKADK_DISP_MB_FREE_CB pFreeCB;
} RKADK_DISP_DATA_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| bEofFlag | Indique si c'est le dernier cadre de données |
| données | Pointeur vers les données |
| u32Len | Longueur des données |
| u32Seq | Numéro de séquence |
| u64Pts | Timbre |
| bBypass | Méthode de transfert de données, true: bypass, false: copie |
| pFreeCB | Pointeur de la fonction de libération des données, doit être défini lorsque bBypass est vrai |

## 11. OSS {#11-osd}

### 11.1 Aperçu général {#111-overview}

Le module OSD fournit des fonctionnalités de filigrane de base

### 11.2 Référence API {#112-api-reference}

#### 11.2.1 RKADK_OSD_Init {#1121-rkadk_osd_init}

**Description**

Initialiser la tâche de filigrane.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_Init(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| pstOsdAttr | Pointeur d'attribut de tâches filigranes | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

**Avis**

L'initialisation répétée n'est pas prise en charge.

#### 11.2.2 RKADK_OSD_Deinit {#1122-rkadk_osd_deinit}

**Description**

Déinitialisez la tâche de filigrane.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_Deinit(RKADK_U32 u32OsdId);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

**Avis**

La déinitialisation répétée n'est pas prise en charge.

#### 11.2.3 RKADK_OSD_UpdateBitMap {#1123-rkadk_osd_updatebitmap}

**Description**

Contenu du filigrane mis à jour.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_UpdateBitMap(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| pstOsdAttr | Pointeur d'attribut de tâches filigranes | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

**Avis**

Doit être utilisé une fois la tâche de déinitialisation terminée.

#### 11.2.4 RKADK_OSD_AttachToStream {#1124-rkadk_osd_attachtostream}

**Description**

Attachez le filigrane au cours d'eau cible.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_AttachToStream(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_OSD_STREAM_ATTR_S *pstOsdStreamAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux cible | Entrée |
| pstOsdStreamAttr | Pointeur d'information de position du filigrane | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

**Avis**

Le même filigrane ne peut être fixé à plusieurs reprises sur le même type de cours d'eau.

#### 11.2.5 RKADK_OSD_DettachFromStream {#1125-rkadk_osd_dettachfromstream}

**Description**

Enlever le filigrane du flux cible.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_DettachFromStream(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux cible | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

#### 11.2.6 RKADK_OSD_UpdateOsdSize {#1126-rkadk_osd_updateosdsize}

**Description**

Mettre à jour la taille du filigrane.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_UpdateOsdSize(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| pstOsdAttr | Pointeur d'attribut de tâches filigranes | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

#### 11.2.7 RKADK_OSD_UpdateDisplayAttr {#1127-rkadk_osd_updatedisplayattr}

**Description**

Mettre à jour la zone d'affichage du filigrane.

**Syntaxe**

```c
RKADK_S32 RKADK_OSD_UpdateDisplayAttr(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_OSD_STREAM_ATTR_S *pstOsdStreamAttr);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| UD32OsdId | Identification du filigrane | Entrée |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux | Entrée |
| pstOsdStreamAttr | Informations sur l'emplacement du filigrane | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_osd.h Fichier bibliothèque : librkadk.so

### 11.3 Type de données {#113-type-of-data}

Le module filigrane fournit principalement les types de données suivants: RKADK_OSD_ATTR_S: Structure de l'attribut filigrane RKADK_OSD_STREAM_ATTR_S: Structure de l'information de localisation filigrane RKADK_OSD_TYPE_E: Type de recouvrement filigrane

#### 11.3.1 RKADK_OSD_ATTR_S {#1131-rkadk_osd_attr_s}

**Description**

Définir les attributs du filigrane.

**Définition**

```text
typedef struct {
  RKADK_U32 Width;
  RKADK_U32 Height;
  RKADK_VOID *pData;
  RKADK_FORMAT_E Format;
  RKADK_OSD_TYPE_E enOsdType;
} RKADK_OSD_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| Largeur | Largeur du filigrane |
| Hauteur | Hauteur du filigrane |
| pData | Teneur en filigranes |
| Formater | Format du filigrane |
| enOsdType | Type de recouvrement du filigrane |

**Types de données et interfaces connexes**

RKADK_OSD_ATTR_S RKADK_OSD_TYPE_E

#### 11.3.2 RKADK_OSD_STREAM_ATTR_S {#1132-rkadk_osd_stream_attr_s}

**Description**

Définir les informations sur l'emplacement du filigrane.

**Définition**

```text
typedef struct {
  RKADK_BOOL bEnableShow;
  RKADK_U32 Origin_X;
  RKADK_U32 Origin_Y;
} RKADK_OSD_STREAM_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| Origin_X | Position de départ du filigrane X offset |
| Origin_Y | Position de départ du filigrane Dépassement Y |
| bEnableShow | Indique s'il faut afficher le filigrane |

**Types de données et interfaces connexes**

RKADK_OSD_STREAM_ATTR_S

### 11.4 RKADK_OSD_TYPE_E {#114-rkadk_osd_type_e}

**Description**

Définir le type de superposition de filigrane.

**Définition**

```text
typedef enum {
  RKADK_OSD_TYPE_NORMAL = 0, //use encoder do osd
  RKADK_OSD_TYPE_EXTRA,      //use rga do osd
  RKADK_OSD_TYPE_BUTT
} RKADK_OSD_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_OSD_TYPE_NORMAL | Encoder overlay OSD |
| RKADK_OSD_TYPE_EXTRA | RGA recouvrement |

**Avis**

L'encodage JPEG RV1109/RV1126 ne supporte pas le filigrane de superposition encodeur OSD et doit être configuré vers RKADK_OSD_TYPE_EXTRA.

## 12. Le Conseil de sécurité Cumul de l'assurance-chômage {#12-ui-overlay}

### 12.1 Aperçu général {#121-overview}

Fournit la fonction de superposition de l'interface utilisateur pour superposer les images de l'interface utilisateur et vidéo sur les plates-formes VOP monocouches telles que RV1103/RV1106.

### 12.2 Référence API {#122-api-reference}

#### 12.2.1 RKADK_UI_Create {#1221-rkadk_ui_create}

**Description**

Initialiser le module de superposition de l'interface utilisateur

**Syntaxe**

```c
RKADK_S32 RKADK_UI_Create(RKADK_UI_ATTR_S *pstUiAttr, RKADK_MW_PTR *ppUi);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pstUiAttr | Attributs de l'assurance-chômage | Entrée |
| ppUi | Création d'un pointeur de tâches UI | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_ui.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_ui_test

**Voir aussi**

RKADK_UI_Destroy

#### 12.2.2 RKADK_UI_Destroy {#1222-rkadk_ui_destroy}

**Description**

Désinitialisez le module de superposition de l'interface utilisateur

**Syntaxe**

```c
RKADK_S32 RKADK_UI_Destroy(RKADK_MW_PTR pUi);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pUi | Pointeur de tâches UI | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_ui.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_ui_test

**Voir aussi**

RKADK_UI_Create

#### 12.2.3 RKADK_UI_Update {#1223-rkadk_ui_update}

**Description**

Actualiser les données de l'interface utilisateur.

**Syntaxe**

```c
RKADK_S32 RKADK_UI_Update(RKADK_MW_PTR pUi, RKADK_UI_FRAME_INFO *pstUiFrameInfo);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| pUi | Pointeur de tâches UI | Entrée |
| pstUiFrameInfo | Pointeur des données de l'interface utilisateur | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_ui.h Fichier bibliothèque : librkadk.so

**Exemple**

rkadk_ui_test

### 12.3 Type de données {#123-type-of-data}

RKADK_UI_ATTR_S: Structure des attributs de l'interface utilisateur RKADK_UI_FRAME_INFO: Structure des données de l'interface utilisateur

#### 12.3.1 RKADK_UI_ATTR_S {#1231-rkadk_ui_attr_s}

**Description**

Définir la structure des attributs de l'assurance-chômage.

**Définition**

```text
typedef struct {
  RKADK_U32 u32DispX;
  RKADK_U32 u32DispY;
  RKADK_U32 u32DispWidth;
  RKADK_U32 u32DispHeight;
  RKADK_U32 u32DispFrmRt;
  RKADK_U32 u32ImgWidth;
  RKADK_U32 u32ImgHeight;
  RKADK_U32 u32VoLay;
  RKADK_U32 u32VoDev;
  RKADK_U32 u32VoChn;
  RKADK_U32 u32Rotation; //0: 0, 1: 90, 2: 180, 3: 270
  RKADK_BOOL bMirror;
  RKADK_BOOL bFlip;
  RKADK_VO_FORMAT_E enUiVoFormat;
  RKADK_VO_INTF_TYPE_E enUiVoIntfTye;
  RKADK_VO_SPLICE_MODE_E enVoSpliceMode;
} RKADK_UI_ATTR_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32DispX | Zone d'affichage des couches x coordonnées |
| u32Résumé | Zone d'affichage des calques |
| u32DispWidth | Largeur de la zone d'affichage des couches |
| u32Hauteur de l'offre | Hauteur de la zone d'affichage des couches |
| u32mgLargeur | Largeur de l'image du calque |
| u32mgHauteur | Hauteur de l'image du calque |
| u32DispFrmRt | Taux de rafraîchissement du cadre |
| u32VoLay | Numéro de couche vidéo sortie vidéo |
| u32VoDev | Afficher le numéro de périphérique de sortie |
| UC2VChn | Numéro de canal de sortie vidéo, plage de valeurs : [0, VO_MAX_CHN_NUM(128)] |
| u32Rotation | Rotation, valeurs: [0: 0, 1: 90, 2: 180, 3: 270] |
| bMirror | Activer le miroir |
| bFlip | Activer le flip |
| enUiVoFormat | Format de pixel d'image |
| enUiVoIntfTye | Affichage du type d'interface |
| enVoSpliceMode | Mode de composition des couches |

**Types de données et interfaces connexes**

RKADK_VO_FORMAT_E RKADK_VO_INTF_TYPE_E RKADK_VO_SPLICE_MODE_E RKADK_UI_Create

#### 12.3.2 RKADK_UI_FRAME_INFO {#1232-rkadk_ui_frame_info}

**Description**

Définir les données de l'assurance-chômage.

**Définition**

```text
typedef struct {
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_FORMAT_E Format;
  RKADK_VOID *pMblk;
  RKADK_S32 s32MilliSec; //update timeout in millisecond, default: 1000ms
} RKADK_UI_FRAME_INFO;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| u32Largeur | Largeur des données de l'UI |
| u32Hauteur | Hauteur des données de l'UI |
| Formater | Format des données de l'interface utilisateur |
| pMblk | Pointeur des données de l'interface utilisateur |
| S32MilliSec | UI mise à jour timeout, par défaut 1000ms, -1 est bloc |

**Types de données et interfaces connexes**

RKADK_FORMAT_E RKADK_UI_Update

#### 12.3.3 RKADK_FORMAT_E {#1233-rkadk_format_e}

**Description**

Définir le format de pixel.

**Définition**

```text
typedef enum {
  RKADK_FMT_ARGB1555,                                   /* 16-bit RGB               */
  RKADK_FMT_ABGR1555,                                   /* 16-bit RGB               */
  RKADK_FMT_RGBA5551,                                   /* 16-bit RGB               */
  RKADK_FMT_BGRA5551,                                   /* 16-bit RGB               */
  RKADK_FMT_ARGB4444,                                   /* 16-bit RGB               */
  RKADK_FMT_ABGR4444,                                   /* 16-bit RGB               */
  RKADK_FMT_RGBA4444,                                   /* 16-bit RGB               */
  RKADK_FMT_BGRA4444,                                   /* 16-bit RGB               */
  RKADK_FMT_ARGB8888,                                   /* 32-bit RGB               */
  RKADK_FMT_ABGR8888,                                   /* 32-bit RGB               */
  RKADK_FMT_RGBA8888,                                   /* 32-bit RGB               */
  RKADK_FMT_BGRA8888,                                   /* 32-bit RGB               */
  RKADK_FMT_2BPP,
  RKADK_FMT_YUV420SP,
  RKADK_FMT_YUV420SP_10BIT,
  RKADK_FMT_YUV422SP,
  RKADK_FMT_BUTT,
} RKADK_FORMAT_E;
```

**Types de données et interfaces connexes**

RKADK_UI_FRAME_INFO

## 13. Paramètres {#13-parameter-settings}

### 13.1 Aperçu général {#131-overview}

Le module de réglage des paramètres est fortement lié à la forme du produit. En combinant et en utilisant des structures communes de données, on définit une structure de données adaptée à la forme du produit. Ce module permet d'obtenir des paramètres spécifiés, d'enregistrer des paramètres spécifiés et de restaurer les paramètres par défaut. Pour faciliter l'édition, les paramètres sont stockés sous forme de fichiers ini. Vous pouvez spécifier le chemin ini par défaut en définissant la variable d'environnement rkadk_default_ini_path. Le chemin par défaut est /oem/usr/etc.

```text
export rkadk_default_ini_path=/oem/usr/etc
```

### 13.2 Référence API {#132-api-reference}

#### 13.2.1 RKADK_PARAM_Init {#1321-rkadk_param_init}

**Description**

Module de paramètres d'initialisation

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_Init(char *globalSetting, char **sesnorSettingArrary);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| globalSetting | Emplacement du fichier de configuration global ini | Entrée |
| sesnorSettingArrary | Chemin du fichier de configuration du capteur ini | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Avant de démarrer un module, RKADK_PARAM_Init doit être appelé d'abord pour initialiser le module de paramètre. Si globalSetting n'est pas défini, le chemin par défaut RKADK_PARAM_PATH est utilisé. Si sesnorSettingArrary n'est pas défini, le chemin par défaut RKADK_PARAM_PATH_SENSOR_PREFIX est utilisé. Le préfixe de fichier de configuration du capteur est par défaut rkadk_setting_sensor_n.ini, _n est l'identifiant de la caméra du capteur, et le numéro de série commence à 0.

**Exemple**

rkadk_record_test

**Voir aussi**

Aucun

#### 13.2.2 RKADK_PARAM_GetCamParam {#1322-rkadk_param_getcamparam}

**Description**

Obtenez les paramètres liés à la caméra.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_GetCamParam(RKADK_S32 s32CamID, RKADK_PARAM_TYPE_E enParamType, RKADK_VOID *pvParam);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| s32CamID | ID de la caméra | Entrée |
| enParamType | Type de paramètre | Entrée |
| pvParam | Pointeur de paramètres obtenu | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

rkadk_record_test

**Voir aussi**

RKADK_PARAM_SetCamParam

#### 13.2.3 RKADK_PARAM_SetCamParam {#1323-rkadk_param_setcamparam}

**Description**

Définir les paramètres liés à la caméra.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_SetCamParam(RKADK_S32 s32CamID, RKADK_PARAM_TYPE_E enParamType, const RKADK_VOID *pvParam);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| s32CamID | ID de la caméra | Entrée |
| enParamType | Type de paramètre | Entrée |
| pvParam | Définir le pointeur des paramètres | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

rkadk_record_test

**Voir aussi**

RKADK_PARAM_GetCamParam

#### 13.2.4 RKADK_PARAM_GetCommParam {#1324-rkadk_param_getcommparam}

**Description**

Obtenez des paramètres communs.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_GetCommParam(RKADK_PARAM_TYPE_E enParamType, RKADK_VOID *pvParam);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| enParamType | Type de paramètre | Entrée |
| pvParam | Pointeur de paramètres obtenu | Sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h

Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

rkadk_record_test

**Voir aussi**

RKADK_PARAM_SetCommParam

#### 13.2.5 RKADK_PARAM_SetCommParam {#1325-rkadk_param_setcommparam}

**Description**

Définir les paramètres communs.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_SetCommParam(RKADK_PARAM_TYPE_E enParamType, const RKADK_VOID *pvParam);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| enParamType | Type de paramètre | Entrée |
| pvParam | Définir le pointeur des paramètres | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

rkadk_record_test

**Voir aussi**

RKADK_PARAM_GetCommParam

#### 13.2.6 RKADK_PARAM_SetDefault {#1326-rkadk_param_setdefault}

**Description**

Restaurer la configuration par défaut.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_SetDefault(RKADK_VOID);
```

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

#### 13.2.7 RKADK_PARAM_GetResolution {#1327-rkadk_param_getresolution}

**Description**

RKADK_PARAM_RES_E est utilisé pour convertir en résolution spécifique.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_GetResolution(RKADK_PARAM_RES_E type, RKADK_U32 *width, RKADK_U32 *height);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| type | Type de résolution | Entrée |
| largeur | Largeur de résolution convertie | sortie |
| hauteur | Résolution convertie haute | sortie |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Autres valeurs | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

Aucun

**Voir aussi**

RKADK_PARAM_GetResType

#### 13.2.8 RKADK_PARAM_GetResType {#1328-rkadk_param_getrestype}

**Description**

Convertir la résolution en RKADK_PARAM_RES_E.

**Syntaxe**

```c
RKADK_PARAM_RES_E RKADK_PARAM_GetResType(RKADK_U32 width, RKADK_U32 height);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| largeur | Largeur de résolution | Entrée |
| hauteur | Hauteur de résolution | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| Correspondant RKADK_PARAM_RES_E | Succès |
| RKADK_RES_BUTT | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

Aucun

**Voir aussi**

RKADK_PARAM_GetResolution

#### 13.2.9 RKADK_PARAM_GetVencChnId {#1329-rkadk_param_getvencchnid}

**Description**

Obtenez le numéro de canal VENC correspondant à Record, Photo et Stream.

**Syntaxe**

```c
RKADK_S32 RKADK_PARAM_GetVencChnId(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType);
```

**Paramètres**

| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| u32CamId | ID de la caméra | Entrée |
| enStrmType | Type de flux | Entrée |

** Valeur de retour**

| Valeur de retour | Descriptif |
| --- | --- |
| Numéro de canal correspondant à la CEVN | Succès |
| -1 | Défaut |

**Exigence**

En-tête : rkadk_param.h Fichier bibliothèque : librkadk.so

**Avis**

Cette interface ne peut être appelée qu'après avoir appelé RKADK_PARAM_Init pour initialiser le module de paramètres.

**Exemple**

Aucun

**Voir aussi**

Aucun

### 13.3 Type de données {#133-type-of-data}

Le module de paramètres fournit principalement les types de données suivants : RKADK_DEFPARAM_PATH : chemin de fichier de configuration global ini par défaut RKADK_DEFPARAM_PATH_SENSOR_PREFIX : chemin de fichier de configuration par défaut Capteur ini RKADK_PARAM_PATH : chemin de fichier de configuration global ini RKADK_PARAM_PATH_SENSOR_PREFIX : chemin de fichier de configuration de capteur ini RKADK_PARAM_TYPE_E : recensement du type de paramètre RKADK_PARAM_RES_E : dénombrement du type de résolution RKADK_STREAM_TYPE_E : recensement du type de flux de données RKADK_PARAM_CODEC_CFG_S: Type de codage structure de configuration RKADK_PARAM_BITRATE_S: Taux de bit structure de configuration RKADK_PARAM_REC_TIME_S: Durée d'enregistrement structure de configuration RKADK_PARAM_GOP_S: VENC GOP structure de configuration RKADK_VQE_MODE_E: Encensement de l'amélioration de la qualité du son en entrée audio RKADK_MIC_TYPE_E: Encensement du type de canal de périphérique audio

#### 13.3.1 RKADK_DEFPARAM_PATH {#1331-rkadk_defparam_path}

**Description**

Le chemin de fichier de configuration global ini par défaut stocke la configuration partagée par chaque capteur et est utilisé pour restaurer la configuration par défaut.

**Définition**

```text
#define RKADK_DEFPARAM_PATH "/oem/usr/etc/rkadk_defsetting.ini"
```

#### 13.3.2 RKADK_DEFPARAM_PATH_SENSOR_PREFIX {#1332-rkadk_defparam_path_sensor_prefix}

**Description**

Le chemin de fichier de configuration par défaut du capteur ini stocke la configuration unique de chaque capteur et est utilisé pour restaurer la configuration par défaut.

**Définition**

```text
#define RKADK_DEFPARAM_PATH_SENSOR_PREFIX "/oem/usr/etc/rkadk_defsetting_sensor"
```

**Avis**

Le préfixe de fichier de configuration du capteur est par défaut rkadk_defsetting_sensor_n.ini, _n est l'identifiant de la caméra du capteur, et le numéro de série commence à 0.

#### 13.3.3 RKADK_PARAM_PATH {#1333-rkadk_param_path}

**Description**

Le chemin de configuration global ini, qui stocke les configurations communes de tous les capteurs.

**Définition**

```text
#define RKADK_PARAM_PATH "/data/rkadk/rkadk_setting.ini"
```

#### 13.3.4 RKADK_PARAM_PATH_SENSOR_PREFIX {#1334-rkadk_param_path_sensor_prefix}

**Description**

Chemin de fichier de configuration du capteur ini, qui stocke la configuration unique de chaque capteur. Utilisé pour enregistrer de nouvelles configurations lors du changement de résolution d'enregistrement, de type Codec et d'autres opérations.

**Définition**

```text
#define RKADK_PARAM_PATH_SENSOR_PREFIX "/data/rkadk/rkadk_setting_sensor"
```

**Avis**

Le préfixe de fichier de configuration du capteur est par défaut rkadk_setting_sensor_n.ini, _n est l'identifiant de la caméra du capteur et le numéro de série commence à 0.

#### 13.3.5 RKADK_PARAM_TYPE_E {#1335-rkadk_param_type_e}

**Description**

Définir le type de paramètre de dénombrement.

**Définition**

```text
typedef enum {
  /* Cam Dependent Param */
  RKADK_PARAM_TYPE_FPS,             /* framerate */
  RKADK_PARAM_TYPE_GOP,             /* gop */
  RKADK_PARAM_TYPE_RES,             /* specify RKADK_PARAM_RES_E(record) */
  RKADK_PARAM_TYPE_PHOTO_RES,       /* specify RKADK_PARAM_RES_E(photo) */
  RKADK_PARAM_TYPE_STREAM_RES,      /* specify RKADK_PARAM_RES_CFG_S(record_main,
record_sub, photo, stream, live) */
  RKADK_PARAM_TYPE_CODEC_TYPE,      /* specify RKADK_PARAM_CODEC_CFG_S(record) */
  RKADK_PARAM_TYPE_BITRATE,         /* encode bitrate,specify RKADK_PARAM_BITRATE_S */
  RKADK_PARAM_TYPE_FLIP,            /* bool */
  RKADK_PARAM_TYPE_MIRROR,          /* bool */
  RKADK_PARAM_TYPE_LDC,             /* ldc level [0,255] */
  RKADK_PARAM_TYPE_ANTIFOG,         /* antifog value, [0,10] */
  RKADK_PARAM_TYPE_WDR,             /* wdr level, [0,10] */
  RKADK_PARAM_TYPE_HDR,             /* 0: normal, 1: HDR2, 2: HDR3, [0,2] */
  RKADK_PARAM_TYPE_RECORD_TYPE,     /* specify RKADK_REC_TYPE_E */
  RKADK_PARAM_TYPE_RECORD_TIME,     /* specify RKADK_PARAM_REC_TIME_S, record time(s) */
  RKADK_PARAM_TYPE_PRE_RECORD_TIME, /* pre record time, unit in second(s) */
  RKADK_PARAM_TYPE_PRE_RECORD_MODE, /* pre record mode, specify MUXER_PRE_RECORD_MODE_E */
  RKADK_PARAM_TYPE_SPLITTIME,       /* specify RKADK_PARAM_REC_TIME_S, manual splite time(s)
*/
  RKADK_PARAM_TYPE_FILE_CNT,        /* record file count, maximum RECORD_FILE_NUM_MAX */
  RKADK_PARAM_TYPE_LAPSE_INTERVAL,  /* specify RKADK_PARAM_REC_TIME_S, lapse interval(s) */
  RKADK_PARAM_TYPE_LAPSE_MULTIPLE,  /* lapse multiple */
  RKADK_PARAM_TYPE_JPEG_SLICE,      /* enable/disable JPEG slice */
  RKADK_PARAM_TYPE_SLICE_HEIGHT,    /* set JPEG slice height */
  RKADK_PARAM_TYPE_INPUT_FMT,       /* set vi input format */
  RKADK_PARAM_TYPE_INPUT_BUFCNT,    /* set vi input buffer count */
  RKADK_PARAM_TYPE_ENABLE_AUDIO,    /* enable record audio */
  RKADK_PARAM_TYPE_MUTE,            /* mute specifies sensor, bool */

  /* COMM Dependent Param */
  RKADK_PARAM_TYPE_REC_MUTE,        /* record audio mute, bool */
  RKADK_PARAM_TYPE_VOLUME,          /* speaker volume, [0,100] */
  RKADK_PARAM_TYPE_MIC_VOLUME,      /* mic volume, [0,100] */
  RKADK_PARAM_TYPE_BUTT
} RKADK_PARAM_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_PARAM_TYPE_FPS | Taux de couverture |
| RKADK_PARAM_TYPE_GOP | Intervalle de trame, RKADK_PARAM_GOP_S |
| RKADK_PARAM_TYPE_RES | Résolution vidéo, RKADK_PARAM_RES_E |
| RKADK_PARAM_TYPE_PHOTO_RES | Résolution photo, RKADK_PARAM_RES_E |
| RKADK_PARAM_TYPE_STREAM_RES | Définit la résolution du dénombrement de flux spécifié par RKADK_STREAM_TYPE_E |
| RKADK_PARAM_TYPE_CODEC_TYPE | Type d'encodage vidéo, RKADK_PARAM_CODEC_CFG_S |
| RKADK_PARAM_TYPE_BITRATE | Débit, RKADK_PARAM_BITRATE_S |
| RKADK_PARAM_TYPE_FLIP | Dépliez-vous de haut en bas |
| RKADK_PARAM_TYPE_MIRROR | Miroir gauche et droite |
| RKADK_PARAM_TYPE_LDC | Correction de distorsion[0,255] |
| RKADK_PARAM_TYPE_ANTIFOG | Dehaze[0,10] |
| RKADK_PARAM_TYPE_WDR | Large gamme dynamique[0,10] |
| RKADK_PARAM_TYPE_HDR | Imagerie à haute portée dynamique[0,10] |
| RKADK_PARAM_TYPE_RECORD_TYPE | Type d'enregistrement, RKADK_REC_TYPE_E |
| RKADK_PARAM_TYPE_RECORD_TIME | Durée d'enregistrement, enregistrement du flux principal et sous-stream paramètre de paramètres de durées différentes, RKADK_PARAM_REC_TIME_S |
| RKADK_PARAM_TYPE_PRE_RECORD_TIME | Durée préenregistrée |
| RKADK_PARAM_TYPE_PRE_RECORD_MODE | Mode pré-enregistrement, 0: pas de pré-enregistrement, 1: fractionner manuellement le pré-enregistrement, 2: premier pré-enregistrement de fichier, 3: tous les fichiers pré-enregistrement |
| RKADK_PARAM_TYPE_SPLITTIME | Séparer manuellement la durée de l'enregistrement. Le flux vidéo principal et le sous-stream du paramètre de la prise en charge vidéo différentes durées, RKADK_PARAM_REC_TIME_S |
| RKADK_PARAM_TYPE_FILE_CNT | Nombre de fichiers d'enregistrement simultané, le maximum est 2 |
| RKADK_PARAM_TYPE_LAPSE_INTERVAL | Durée d'enregistrement en temps écoulé, configuration de différentes durées de la prise en charge du flux principal et du sous-stream, RKADK_PARAM_REC_TIME_S |
| RKADK_PARAM_TYPE_LAPSE_MULTIPLE | La relation multiple entre la durée de lecture du fichier vidéo time-lapse et le temps réel de contenu de l'écran |

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_PARAM_TYPE_JPEG_SLICE | Indique s'il faut activer JPEG Slice |
| RKADK_PARAM_TYPE_SLICE_HEIGHT | JPEG Coupe haute |
| RKADK_PARAM_TYPE_INPUT_FMT | VI. Format d ' entrée |
| RKADK_PARAM_TYPE_INPUT_BUFCNT | VI Nombre de tampons |
| RKADK_PARAM_TYPE_ENABLE_AUDIO | Indique s'il faut activer le canal audio d'enregistrement du capteur |
| RKADK_PARAM_TYPE_MUTE | Indique s'il faut activer spécifie le silence d'enregistrement du capteur |
| RKADK_PARAM_TYPE_REC_MUTE | Indique s'il faut activer tous les enregistrements muets |
| RKADK_PARAM_TYPE_VOLUME | Volume de l'orateur[0,100] |
| RKADK_PARAM_TYPE_MIC_VOLUME | Volume du microphone[0,100] |

**Avis**

Antifog, WDR, HDR et autres paramètres liés au matériel camere, en plus d'appeler RKADK_PARAM_SetCamParam pour définir l'ini, vous devez également appeler l'interface correspondante du ISP pour le faire effectivement prendre effet. RKADK_PARAM_TYPE_LAPSE_MULTIPLE : la relation entre la durée de lecture du fichier vidéo en retard et le temps réel de contenu de l'écran est liée au taux d'image. Par exemple, le taux d'images de la vidéo ordinaire est de 30fps, et la vidéo chronométrée est de 1fps, puis le multiple est de 30. Lorsque RV1126/RV1109 commute des résolutions et que la résolution photo n'est pas réglée à la résolution maximale prise en charge du capteur, elle doit être compatible avec la résolution du flux principal d'enregistrement. RKADK_PARAM_TYPE_REC_MUTE: Doit être utilisé avec RKADK_RECORD_GetAencChn et RK_MPI_AENC_SetMute.

**Types de données et interfaces connexes**

RKADK_PARAM_GetCamParam RKADK_PARAM_SetCamParam RKADK_PARAM_GetCommParam RKADK_PARAM_SetCommParam

#### 13.3.6 RKADK_PARAM_RES_E {#1336-rkadk_param_res_e}

**Description**

Définit le type de dénombrement d'événement de lecture.

**Définition**

```text
typedef enum {
  RKADK_RES_480P = 0, /* 848*480 */
  RKADK_RES_720P,     /* 1280*720 */
  RKADK_RES_1080P,    /* 1920*1080 */
  RKADK_RES_1296P,    /* 2304*1296 */
  RKADK_RES_1440P,    /* 2560*1440 */
  RKADK_RES_1520P,    /* 2688*1520 */
  RKADK_RES_1600P,    /* 2560*1600 */
  RKADK_RES_1620P,    /* 2880*1616, height 8 alignment */
  RKADK_RES_1944P,    /* 2592*1944 */
  RKADK_RES_2160P,    /* 3840*2160 */
  RKADK_RES_3456P,    /* 4608*3456 */
  RKADK_RES_4000P,    /* 6000*4000 */
  RKADK_RES_4480P,    /* 6720*4480 */
  RKADK_RES_4275P,    /* 7600*4275 */
  RKADK_RES_4320P,    /* 7680*4320 */
  RKADK_RES_3672P,    /* 6528*3672 */
  RKADK_RES_BUTT,
} RKADK_PARAM_RES_E;
```

**Types de données et interfaces connexes**

RKADK_PARAM_GetResolution RKADK_PARAM_GetResType

#### 13.3.7 RKADK_STREAM_TYPE_E {#1337-rkadk_stream_type_e}

**Description**

Définir le type de dénombrement du flux.

**Définition**

```text
typedef enum {
  RKADK_STREAM_TYPE_SENSOR,
  RKADK_STREAM_TYPE_VIDEO_MAIN,
  RKADK_STREAM_TYPE_VIDEO_SUB,
  RKADK_STREAM_TYPE_SNAP,
  RKADK_STREAM_TYPE_PREVIEW,
  RKADK_STREAM_TYPE_LIVE,
  RKADK_STREAM_TYPE_DISP,
  RKADK_STREAM_TYPE_BUTT
} RKADK_STREAM_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_STREAM_TYPE_VIDEO_MAIN | Flux principal de la vidéo |
| RKADK_STREAM_TYPE_VIDEO_SUB | Sous-stream vidéo |
| RKADK_STREAM_TYPE_SNAP | Prendre des photos |
| RKADK_STREAM_TYPE_PREVIEW | Aperçu à distance |
| RKADK_STREAM_TYPE_LIVE | Diffusion en direct |
| RKADK_STREAM_TYPE_DISP | Aperçu local |
| RKADK_STREAM_TYPE_SENSOR | Capteur |

**Types de données et interfaces connexes**

RKADK_PARAM_GetVencChnId

#### 13.3.8 RKADK_PARAM_CODEC_CFG_S {#1338-rkadk_param_codec_cfg_s}

**Description**

Définir la structure de configuration du type d'encodage.

**Définition**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_CODEC_TYPE_E enCodecType;
} RKADK_PARAM_CODEC_CFG_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enStreamType | type de flux |
| enCodecType | encodage type |

**Types de données et interfaces connexes**

RKADK_CODEC_TYPE_E RKADK_STREAM_TYPE_E

#### 13.3.9 RKADK_PARAM_BITRATE_S {#1339-rkadk_param_bitrate_s}

**Description**

Définir la structure de configuration du débit.

**Définition**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 u32Bitrate;
} RKADK_PARAM_BITRATE_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enStreamType | type de flux |
| u32Bitrate | Débit |

**Types de données et interfaces connexes**

RKADK_STREAM_TYPE_E

#### 13.3.10 RKADK_PARAM_REC_TIME_S {#13310-rkadk_param_rec_time_s}

**Description**

Définir la structure de configuration de durée d'enregistrement.

**Définition**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 time;
} RKADK_PARAM_REC_TIME_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enStreamType | Type de flux |
| heure | Durée de l'enregistrement |

**Types de données et interfaces connexes**

RKADK_STREAM_TYPE_E

#### 13.3.11 RKADK_PARAM_GOP_S {#13311-rkadk_param_gop_s}

**Description**

Définir la structure de configuration de l'intervalle d'images VENC I.

**Définition**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 u32Gop;
} RKADK_PARAM_GOP_S;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| enStreamType | type de flux |
| u32Gop | Intervalle de trame |

**Types de données et interfaces connexes**

RKADK_STREAM_TYPE_E

#### 13.3.12 RKADK_VQE_MODE_E {#13312-rkadk_vqe_mode_e}

**Description**

Définit le type de dénombrement d'amélioration de la qualité sonore d'entrée audio

**Définition**

```text
typedef enum {
  RKADK_VQE_MODE_AI_TALK = 0,
  RKADK_VQE_MODE_AI_RECORD,
  RKADK_VQE_MODE_BUTT
} RKADK_VQE_MODE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_VQE_MODE_AI_TALK | Activer AEC, ANR, AGC |
| RKADK_VQE_MODE_AI_RECORD | Activer l'ANR |

#### 13.3.13 RKADK_MIC_TYPE_E {#13313-rkadk_mic_type_e}

**Description**

Définir le type de canal du périphérique audio

**Définition**

```text
typedef enum {
  RKADK_MIC_TYPE_LEFT = 0,
  RKADK_MIC_TYPE_RIGHT,
  RKADK_MIC_TYPE_BOTH,
  RKADK_MIC_TYPE_BUTT
} RKADK_MIC_TYPE_E;
```

** Membres**

| Nom du membre | Descriptif |
| --- | --- |
| RKADK_MIC_TYPE_LEFT | Son de canal gauche |
| RKADK_MIC_TYPE_RIGHT | Son de la bonne chaîne |
| RKADK_MIC_TYPE_BOTH | Double canal |

### 13.4 Introduction des dossiers de l'INI {#134-ini-file-introduction}

#### 13.4.1 Fichier de configuration d'INI mondial {#1341-global-ini-configuration-file}

```text
[version]
version                        = 2.2.0      /* Version */

/* common parameters */
[common]
sensor_count                   = 2          /* Number of Sensors*/
rec_mute                       = FALSE      /* Whether to enable video mute */
speaker_volume                 = 80         /* Speaker volume,[0,100] */
mic_volume                     = 80         /* Microphone volume,[0,100] */
vpss_devcie                    = 1          /* VPSS hardware device type, 0:GPU, 1:RGA */

/* Audio parameters */
[audio]
ai_audio_node                  = hw:0,0     /* AI device node */
ao_audio_node                  = hw:0,0     /* AO device node */
ai_depth                       = 1          /* AI depth */
bit_width                      = 1          /* Sampling accuracy */
channels                       = 1          /* Channels */
mic_type                       = 0          /* Audio device channel mode, specifically
RKADK_MIC_TYPE_E, 0: left channel, 1: right channel, 2: dual channel*/
samplerate                     = 16000      /* Sample rate   */
samples_per_frame              = 576        /* Number of samples per frame*/
bitrate                        = 64000      /* Bitrate */
vqe_mode                       = 1          /* Configure audio input sound quality
enhancement, specifically RKADK_VQE_MODE_E*/
vqe_config_path                = /oem/usr/share/vqefiles/config_aivqe.json /*vqe
configuration file path */
codec_type                     = 8          /* Record and Live Audio encoding types, adapted
to MP3 by default, specifically RKADK_CODEC_TYPE_E */
```

#### 13.4.2 Fichiers de configuration du capteur INI {#1342-sensor-ini-configuration-files}

```text
[sensor]
used_isp                       = TRUE       /* Has the Sensor used ISP? */
max_width                      = 2688       /* Max width */
max_height                     = 1520       /* Max height    */
framerate                      = 30         /* Framerate*/
flip                           = FALSE      /* Flip up and down*/
mirror                         = FALSE      /* Mirror left and right */
ldc                            = 0          /* Lens distortion correction, [0,255] */
wdr                            = 0          /* Wide dynamic range, [0,10] */
hdr                            = 0          /* High dynamic range imaging, [0,10] */
antifog                        = 0          /* Remove fog, [0,10] */
enable_wrap                    = FALSE      /* Whether the VI enables wrap */
wrap_buf_line                  = 1620       /* The line height of the wrap buffer */

/* VI channel configuration parameters */
[vi.0]
chn_id                         = 0                  /* Channel ID */
device_name                    = rkispp_m_bypass    /* Video node path*/
buf_cnt                        = 4                  /* The total number of buffer blocks in
the output channel */
depth                          = 0                  /* VI depth depth  */
width                          = 2688               /* Video width   */
height                         = 1520               /* Video height  */
pix_fmt                        = FBC0               /* VI output format*/
module                         = RECORD_MAIN|PHOTO  /* The usage module of this VI,Options:
NONE/RECORD_MAIN/RECORD_SUB/PREVIEW/PHOTO/LIVE/DISP */

[vi.1]
chn_id                         = 1
device_name                    = rkispp_scale0
buf_cnt                        = 4
depth                          = 0
width                          = 0
height                         = 0
pix_fmt                        = NV12
module                         = RECORD_MAIN|PHOTO

[vi.2]
chn_id                         = 2
device_name                    = rkispp_scale1
buf_cnt                        = 2
depth                          = 0
width                          = 0
height                         = 0
pix_fmt                        = NV12
module                         = NONE

[vi.3]
chn_id                         = 3
device_name                    = rkispp_scale2
buf_cnt                        = 4
depth                          = 0
width                          = 848
height                         = 480
pix_fmt                        = NV12
module                         = RECORD_SUB|PREVIEW|LIVE|DISP

/* Record parameters */
[record]
record_type                    = 0          /* Recording type, specifically
RKADK_REC_TYPE_E*/
file_type                      = 0          /* Video file type, specifically
RKADK_MUXER_FILE_TYPE_E */
pre_record_time                = 0          /* Pre-recording duration */
pre_record_mode                = 0          /* Pre-recorded mode */
lapse_multiple                 = 30         /* The multiple relationship between the
playback duration of a time-lapse video file and the actual screen content duration */
file_num                       = 1          /* Number of files recorded simultaneously,
maximum 2 */
switch_res                     = TRUE       /* Whether to switch resolution */
enable_audio                   = TRUE       /* Whether to enable recording */

/* Record 0 VENC parameters of Main stream  */
[record.0]
record_time                    = 60         /* Recording duration*/
splite_time                    = 60         /* Manually divide video duration */
lapse_interval                 = 60         /* Time-lapse recording duration */
width                          = 2688       /* Video width */
height                         = 1520       /* Video height */
bufsize                        = 10379776   /* The buffer size of the code stream */
framerate                      = 30         /* Venc framerate */
bitrate                        = 8294400    /* Bitrate */
gop                            = 30         /* I frame interval */
profile                        = 100        /* Encoder profile */
codec_type                     = 0          /* Encoding type, specificallyRKADK_CODEC_TYPE_E
*/
venc_chn                       = 0          /* VENC channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = CBR        /* Encoding protocol type, supports CBR, VBR,
AVBR*/
/* The following are advanced encoding parameters. If you need to adjust the encoder effect,
please add them according to your actual needs. For specific instructions, please refer to
the Rockit and MPP documents */
min_qp                         = 10
max_qp                         = 51
min_i_qp                       = 10
max_i_qp                       = 51
frame_min_i_qp                 = 25
frame_min_qp                   = 26
frame_max_i_qp                 = 45
frame_max_qp                   = 48
full_range                     = 1
scalinglist                    = 1
hier_qp_delta                  = -2,0,0,0
hier_frame_num                 = 3,0,0,0
enable_motion_deblur           = 1
motion_deblur_strength         = 0
enable_motion_static_switch    = 0
enable_debreath_effect         = 0
debreath_effect_strength       = 16
thrd_i                         = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
thrd_p                         = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
aq_step_i                      = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
aq_step_p                      = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
qbias_enable                   = 1
qbias_i                        = 171
qbias_p                        = 85
flt_str_i                      = 2
flt_str_p                      = 2
cu_dqp                         = 1
anti_ring                      = 3
anti_line                      = 3
lambda                         = 4
lambda_i                       = 7
atf_str                        = 2
tmvp_en                        = 0
static_frm_num                 = 5
madp16_th                      = 15
skip16_wgt                     = 6
skip32_wgt                     = 6
qbias_arr                     = 3,6,13,144,144,144,144,3,6,13,144,144,171,144,85,85,85,85
aq_rnge_arr                    = 8,8,12,12,12,8,8,12,12,12
lgt_chg_lvl                    = 0
sao_str_i                      = 0
sao_str_p                      = 0
speed                          = 1

/* VENC parameter of the substream Record 1, when file_num = 1, rec.1 does not need to be
configured*/
[record.1]
record_time                    = 60
splite_time                    = 60
lapse_interval                 = 60
width                          = 848
height                         = 480
bufsize                        = 2367488
bitrate                        = 407040
framerate                      = 30
gop                            = 30
profile                        = 100
codec_type                     = 0
venc_chn                       = 1
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = VBR

/* Photo VENC parameters */
[photo]
image_width                    = 3840       /* Image width */
image_height                   = 2160       /* Image_height  */
venc_chn                       = 2          /* VENC channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
enable_combo                   = FALSE      /* Enable the Combo attribute of the encoding
channel */
combo_venc_chn                 = 0          /* Combo data source channel */
qfactor                        = 50         /* For the detailed meaning, please refer to the
RFC2435 protocol. The system default value is 70 and the value range is [1, 99] */
switch_res                     = TRUE       /* Whether to switch resolution */
jpeg_slice                     = FALSE      /* Whether to enable JPEG Slice */
slice_height                   = 0          /* The height of JPEG Slice must not be greater
than max_slice_height*/
max_slice_width                = 0          /* Maximum width of JPEG Slice */
max_slice_height               = 0          /* Maximum height of JPEG Slice*/

/* Remote preview of VENC parameters */
[preview]
width                          = 848        /* Video width */
height                         = 480        /* Video height */
bufsize                        = 2367488
bitrate                        = 407040     /* Bitrate */
framerate                      = 30         /* Venc framerate  */
gop                            = 30         /* I frame interval */
profile                        = 100        /* Encoder profile */
codec_type                     = 0          /* Coding type, specifically RKADK_CODEC_TYPE_E
*/
venc_chn                       = 1          /* Venc channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID */
vpss_chn                       = 0          /* VPSS  channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = VBR        /* Encoding protocol type, supports CBR, VBR,
AVBR */

/* Live VENC parameters */
[live]
width                          = 1280
height                         = 720
bufsize                        = 2367488
bitrate                        = 4194304
framerate                      = 30
gop                            = 30
profile                        = 100
codec_type                     = 0
venc_chn                       = 1
vpss_grp                       = 0
vpss_chn                       = 0
post_aiisp                     = FALSE
rc_mode                        = VBR

/* Local preview parameters */
[display]
x                              = 0                /* Display X coordinate */
y                              = 0                /* Display y coordinate */
width                          = 720              /* Display the width  */
height                         = 1280             /* Display the height */
rotaion                        = 90               /* Degrees of rotation, Options: 0:0,
1:90, 2:180, 3:270 */
vpss_grp                       = 0                /* VPSS GROUP ID */
vpss_chn                       = 0                /* VPSS channel ID */
img_type                       = RGB888           /* Video output format */
vo_device                      = 0                /* Display output device number */
vo_layer                       = 0                /* Video output video layer number */
vo_chn                         = 0                /* VO channel ID */
frame_rate                     = 30               /* VO frame rate */
intf_type                      = default          /* Show interface type, Options:  MIPI,
HDMI, EDP, VGA, DP, HDMI_EDP, LCD, default*/
splice_mode                    = RGA              /* Splice mode, Options: RGA, GPU, BYPASS
*/
```

#### 13.4.3 Précautions de configuration de l'INI {#1343-ini-configuration-precaution}

Configurez le chemin de fichier INI par défaut à travers les variables d'environnement, par exemple : export rkadk_default_ini_path=/oem/usr/etc. Définissez le chemin de fichier INI à travers l'API RKADK_PARAM_Init. Les versions de rkadk_defsetting.ini et rkadk_setting.ini doivent être cohérentes, sinon la détection de la version échouera et la configuration INI par défaut sera utilisée. Lorsque le SDK est mis à jour, les paramètres ini peuvent augmenter ou diminuer, de sorte que vous devez faire attention à ce moment. Le sensor_count représente le nombre réel de capteurs utilisés. Il est réglé en fonction de l'utilisation réelle et ne peut pas être supérieur à RKADK_MAX_SENSOR_CNT. Actuellement, 3 capteurs ont été débrouillés. Si le capteur utilise ISP, used_ispmust sera configuré pour TRUE, et l'échelle sera réalisée directement en configurant la résolution du noeud ISP. Il n'est pas nécessaire de configurer le canal VPSS. vpss_grp et vpss_chn sont tous deux configurés à 0; si le capteur n'utilise pas ISP, used_isp doit être configuré à FALSE et configuré les vpss_grp et vpss_chn correspondants, VPSS est utilisé en interne pour l'échelle. Lorsque la résolution de l'enregistrement, de l'aperçu à distance, de la diffusion en direct, etc. sont les mêmes, il est recommandé de réutiliser VENC (les paramètres du VENCE sont configurés pour être les mêmes) pour améliorer la bande passante et l'utilisation de la mémoire. Lorsque VENC est réutilisé ou que la résolution VENC est la même, il est recommandé de réutiliser les canaux VPSS pour améliorer l'utilisation de la bande passante. Il est recommandé de configurer le gop de la même façon que le framerate pour s'assurer qu'il y en a un que je cadre chaque seconde.

## 14. Exemples {#14-examples}

Les exemples de fonctions sont fournis ci-dessous, et les précautions d'utilisation sont les suivantes: Avant de lancer les exemples, assurez-vous qu'aucune autre application ne occupe le nœud utilisé par l'exemple, comme mediaserver et ispserver. Les paramètres par défaut des exemples sont adaptés aux EVB RK. Lorsque le matériel est différent de notre EVB, les clients doivent spécifier eux-mêmes les paramètres de commande ou ajuster le code.

### 14.1 rkadk_record_test {#141-rkadk_record_test}

**Description**

Test d'enregistrement. Chemin de code rkadk/examples/rkadk_record_test.c Utilisation rapide

```text
./rkadk_record_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -m | Activer le double test de capteur, options : 0(capteur d'ISP), 1(capteurs d'ISP), 2(capteurs d'ISP+AHD) | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -k | Indique si le fichier vidéo est découpé en images I | Pas tranchés |
| -P | Activer l'enregistrement image-in-image | Désactiver |
| -c | Nombre de tampons AVS | 2 |
| -t | Obtenir le délai de retard de vignettes (ms) lorsque le cache de fichier enbale | 3000ms |
| -e | Activer l'EIS | Désactiver |

### 14.2 rkadk_photo_test {#142-rkadk_photo_test}

**Description**

Essais photographiques. Chemin du code /rkadk/examples/rkadk_photo_test.c Utilisation rapide

```text
./rkadk_photo_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -t | Type de données de l'image JPG obtenue | NV12 |
| -m | Activer le double test de capteur, options : 0(capteur d'ISP), 1(capteurs d'ISP), 2(capteurs d'ISP+AHD) | 0 |
| -o | Le chemin du fichier osd | NULL |
| -W | La largeur des os | 0 |
| -H | Le haut de l'osd | 0 |

### 14.3 rkadk_stream_test {#143-rkadk_stream_test}

**Description**

Obtenez le flux audio, encodez-le et envoyez-le dans un fichier; obtenez le flux vidéo, encodez-le et envoyez-le dans un fichier. Chemin du code /rkadk/examples/rkadk_stream_test.c Utilisation rapide

```text
./rkadk_stream_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -M | Mode test: audio, vidéo | audio |
| -e | Type de codage | Pcm |
| -o | Chemin de fichier de sortie | -Tmp/ai.pcm |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -m | Activer le double test de capteur, options: 0(capteur d'ISP), 1(capteurs d'ISP), 2(capteurs d'ISP+AHD) | 0 |

### 14.4 rkadk_player_test {#144-rkadk_player_test}

**Description**

Test de lecture de fichiers locaux. Chemin du code /rkadk/examples/rkadk_player_test.c Utilisation rapide

```text
./rkadk_player_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -i | Chemin du fichier de lecture | /etc/bsa_file/8k8bpsMono.wav |
| -x | Affichage vidéo démarrage x coordonnées | 0 |
| -y | Affichage vidéo début de la coordonnée y | 0 |
| -W | Largeur de l'affichage vidéo | Largeur physique de l'écran |
| -H | Hauteur de l'écran vidéo | Hauteur physique de l'écran |
| -r | Angle de rotation vidéo, option: 0, 90, 180, 270 | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -m | Miroir vidéo | désactiver |
| -f | Flip vidéo | désactiver |
| -a | Indique s'il faut activer la lecture audio, option : 0 (désactiver), 1 (activer) | 1 |
| -v | Indique s'il faut activer la lecture vidéo | désactiver |
| -s | Définir la méthode de synthèse des couches, option: 0(RGA), 1(GPU), 2(ByPass) | 0 |
| -P | Format de pixel d'écran, option: 0(RGB888), 1(NV12), 2(RGB565) | 0 |
| -I | Affichage du type d'interface, option: 0(DEFAILT), 1(MIPI), 2(LCD) | 1106: 0, autres plates-formes: 1 |
| -F | Taux de rafraîchissement du cadre | 30 |
| -t | RTSP protocole de transmission, option: 0(udp), 1(tcp) | 0 |
| -b | Activer l'écran noir après la lecture | désactiver |
| -T | temps de sortie de l'exploitation de la prise de courant d'entrée/sortie, unité ms | Bloquer, pas de temps mort |
| -l | ID de la couche VO | 0 |
| -O | Numéro de tampon de sortie Vdec | 3 [1, 8] |
| -D | Activer la bibliothèque demuxer de tiers | désactiver |

**Avis**

Lors de la lecture de fichiers vidéo, -v est nécessaire pour activer la lecture vidéo. Le miroir/la glissade ne peut pas être réglé en même temps que la rotation.

### 14.5 rkadk_thumb_test {#145-rkadk_thumb_test}

Obtenez le test de vignette de fichier. Chemin du code /rkadk/examples/rkadk_thumb_test.c Utilisation rapide

```text
Get MP4 thumbnail: ./rkadk_thumb_test -i test_file.mp4
Get JPG thumbnail: ./rkadk_thumb_test -i test_file.jpg -f jpg -t MPF1
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -i | Chemin du fichier d'essai | Aucun |
| -f | Format de fichier: mp4, jpg | Les données sont disponibles sur le site internet de l'Agence. |
| -t | Types de vignettes JPG : DCF, MPF1, MPF2 | DCF |
| -T | Type de vignette de sortie: JPG, NV12, RGB565, RGB888 | JPG |
| -W | Largeur des ongles | Tirer de ini |
| -H | Hauteur des ongles | Tirer de ini |

### 14.6 rkadk_rtsp_test {#146-rkadk_rtsp_test}

RTSP test en direct. Chemin du code /rkadk/examples/rkadk_rtsp_test.c Utilisation rapide

```text
1. Start wifi on the board end
2. Run the board end./rkadk_rtsp_test
3. Open VLC on PC -> Media -> Open network streaming -> Enter the network URL: rtsp://board
end ip address/live/main_stream
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -o | Le chemin du fichier osd | /userdata/rkadk_ARGB8888 |

### 14.7 rkadk_rtmp_test {#147-rkadk_rtmp_test}

RT test en direct. Chemin du code /rkadk/examples/rkadk_rtmp_test.c Utilisation rapide

```text
1. Start wifi on the board
2. Run ./rkadk_rtmp_test on the board
3. Open VLC on the PC -> Media -> Open network streaming -> Enter the network URL:
rtmp://The ip address of the board::1935/live/substream
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |

### 14.8 rkadk_storage_test {#148-rkadk_storage_test}

**Description**

Essai du module de stockage. Chemin du code /rkadk/examples/rkadk_storage_test.c Utilisation rapide

```text
./rkadk_storage_test
```

Option Aucune

**Avis**

Ce test génère un fichier mp4 avec tous les 0s écrits dans lui pour tester des fonctions et des interfaces telles que la suppression automatique et l'obtention de la liste de fichiers. Le fichier mp4 n'a pas de données réelles et ne peut pas être joué.

### 14.9 rkadk_disp_test {#149-rkadk_disp_test}

Essais d'aperçu locaux. Chemin du code /rkadk/examples/rkadk_disp_test.c Utilisation rapide

```text
./rkadk_disp_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |

### 14.10 rkadk_ui_test {#1410-rkadk_ui_test}

Test de recouvrement de l'UI. Chemin du code /rkadk/examples/rkadk_ui_test.c Utilisation rapide

```text
./rkadk_ui_test
```

Option

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -I | ID de la caméra | 0 |
| -p | Le chemin du répertoire de fichier de configuration ini | /données/rkadk |
| -W | Largeur de la zone d'affichage | 720 |
| -H | Hauteur de la zone d'affichage | 1280 |
| -f | Format de pixel de l'écran, option: 0(RGB888), 1(NV12), 2(RGB565), 3(RGB444) | 0 |

### 14.11 rkadk_muxer_test {#1411-rkadk_muxer_test}

Essais de uxer. Chemin du code /rkadk/examples/rkadk_muxer_test.c Utilisation rapide

```text
./rkadk_muxer_test
```

Options

| Options | Descriptif | Par défaut |
| --- | --- | --- |
| -a | Activer la fonction ISP intégrée. Saisissez cette option pour activer la fonction ISP intégrée. S'il n'y a pas de paramètres, la valeur par défaut sera utilisée. Le paramètre est le chemin vers le dossier où se trouve le fichier aiq. | /etc/iqfiles |
| -W | Largeur de la vidéo | 1920 |
| -H | Hauteur de la vidéo | 1080 |
| -f | Cadre | 30 |
| -C | Type de codec, option: 0(H264), 1(H265) | H264 |
| -d | Noeud du périphérique audio | comment:0,0 |
| -k | fragment de cadre clé | Désactiver |
| -c | Nombre de flux, options: 1 flux principal, 2 flux principal + sous flux) | 1 |
| -t | Traitement du flux de tiers | Activer |
| -A | Activer l'audio | Activer |
| -p | Heure(s) pré-enregistrement | 0 |
| -I | Fichier tiers I frame | null |
| -P | Fichier de cadre tiers P | null |
| -n | Écrire le numéro du flux | -1 |

{% endraw %}
