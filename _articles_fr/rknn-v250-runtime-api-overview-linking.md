---
layout: article
title: RKNN Runtime C API V2.5.0 — Plateformes, en-têtes et liens
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-overview-linking
slug: rknn-v250-runtime-api-overview-linking
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Plateformes, en-têtes et liens . Paramètres complets, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Plateformes, en-têtes et liens . Paramètres complets, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-overview-linking/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Portée et source de la plate-forme {#platform-scope-and-source}

Cet article suit le PDF du fournisseur RKNN V2.5.0. Seuls les puces et les interfaces listées dans la source sont en champ d'application. Pour une carte ArmSoM, vérifiez d'abord les versions SoC, NPU, Toolkit/Runtime, SDK/BSP et noyau. Aucune validation matérielle ArmSoM n'a été effectuée; les exemples de sources et les mesures ne sont pas des résultats de test ArmSoM.

## Navigation des séries {#series-navigation}

- [Platforms, en-têtes et liens](/fr/articles/rknn-v250-runtime-api-overview-linking/)
- [Propriété de mémoire et flux de copie générale/zéro](/fr/articles/rknn-v250-runtime-api-conventions-zero-copy/)
- [Drapeaux d'installation, de contexte et d'initialisation](/fr/articles/rknn-v250-runtime-api-device-context/)
- [Requêtes de modèle, de tenseur et de forme dynamique](/fr/articles/rknn-v250-runtime-api-query/)
- [Input, exécution, sortie et formes dynamiques](/fr/articles/rknn-v250-runtime-api-inference/)
- [Affichage et synchronisation de la mémoire du capteur](/fr/articles/rknn-v250-runtime-api-tensor-memory/)
- [APIs de multiplication de matrice et formes dynamiques](/fr/articles/rknn-v250-runtime-api-matmul/)
- [Inscription et attributs de l'opérateur personnalisé](/fr/articles/rknn-v250-runtime-api-custom-operators/)
- [Codes d'état, tenseurs, types de mémoire et d'extension](/fr/articles/rknn-v250-runtime-api-types-common/)
- [Structures de multiplication de matrice](/fr/articles/rknn-v250-runtime-api-types-matmul/)
- [Types d'opérateurs personnalisés et migration de l'API obsolète](/fr/articles/rknn-v250-runtime-api-types-custom-migration/)

{% raw %}

<!-- source EN p6 unit 0 -->

## 1. Manuel de référence Aperçu {#1-reference-manual-overview}

<!-- source EN p6 unit 1 -->

L'API RKNN C est l'interface de langage C pour RKNPU Runtime (runtime library). En utilisant l'API RKNN C, les développeurs peuvent utiliser la puissance de calcul du NPU pour effectuer des tâches efficaces de calcul d'inférence ou de multiplication de matrices de modèles RKNN. Cet article explique chaque fonction, structure de données et définition de code de retour de l'API RKNN C.

<!-- source EN p6 unit 2 -->

### 1.1 Version applicable {#11-applicable-version}

<!-- source EN p6 unit 3 -->

Ce document correspond à la version V2.5.0 de RKNPU Runtime (voir Historique de révision). Les interfaces décrites dans ce document sont basées sur V2.5.0.

<!-- source EN p6 unit 4 -->

### 1.2 Plateformes soutenues {#12-supported-platforms}

<!-- source EN p6 unit 5 -->

Ce document s'applique aux plateformes matérielles suivantes:

<!-- source EN p6 unit 6 -->

RV1103

<!-- source EN p6 unit 7 -->

RV1103B

<!-- source EN p6 unit 8 -->

RV1106

<!-- source EN p6 unit 9 -->

RV1106B

<!-- source EN p6 unit 10 -->

RV1126B

<!-- source EN p6 unit 11 -->

RK2118

<!-- source EN p6 unit 12 -->

RK3562

<!-- source EN p6 unit 13 -->

Série RK3566

<!-- source EN p6 unit 14 -->

Série RK3568

<!-- source EN p6 unit 15 -->

Série RK3576

<!-- source EN p6 unit 16 -->

Série RK3588

<!-- source EN p6 unit 17 -->

### 1.3 En-tête des fichiers et bibliothèque d'exécution {#13-header-files-and-runtime-library}

<!-- source EN p6 unit 18 -->

Selon différentes caractéristiques fonctionnelles, l'interface de l'API RKNN C peut être divisée en trois parties. Les relations correspondantes entre les fonctions, les définitions de la structure des données et les fichiers d'en-tête de chaque partie sont les suivantes:

<!-- source EN p6 unit 19 -->

1. -rknn_api.h - définit l'interface de base et la structure des données pour le déploiement du modèle RKNN.

<!-- source EN p6 unit 20 -->

2. -rknn_matmul_api.h - définit l'interface de multiplication de matrice et la structure des données.

<!-- source EN p6 unit 21 -->

3. -rknn_custom_op.h , définit l'interface d'opérateur et la structure des données.

<!-- source EN p7 unit 22 -->

## 2. Compilation et couplage {#2-compilation-and-linking}

<!-- source EN p7 unit 23 -->

Lorsque les développeurs compilent des applications, ils doivent inclure le fichier d'en-tête où se trouve la fonction d'interface, et un lien vers la bibliothèque d'exécution RKNPU correspondante selon la plate-forme matérielle et le type de système utilisé. Ce qui suit décrit les fichiers d'en-tête de l'API RKNN C et les fichiers de bibliothèque d'exécution.

<!-- source EN p7 unit 24 -->

### 2.1 Linux {#21-linux}

<!-- source EN p7 unit 25 -->

1. Pour les RK3562 , RK3566 série, RK3568 série, RK3576 série, RK3588 série et RV1126B plate-formes matérielles, le fichier de bibliothèque d'exécution RKNPU est librknnrt.so dans le répertoire `&lt;sdk_path&gt;`/rknpu2/runtime, où `&lt;sdk_path&gt;` est le chemin vers le kit de développement logiciel NPU Rockchip.

<!-- source EN p7 unit 26 -->

2. Pour les plateformes matérielles RV1106/RV1103/RV1106B/RV1103B, le fichier de bibliothèque d'exécution RKNPU est librknnmrt.so dans le répertoire `&lt;sdk_path&gt;`/rknpu2/runtime.

<!-- source EN p7 unit 27 -->

### 2.2 Android {#22-android}

<!-- source EN p7 unit 28 -->

Il y a deux façons d'appeler l'API RKNN sur la plate-forme Android:

<!-- source EN p7 unit 29 -->

1) L'application peut lier directement librknnrt.so.

<!-- source EN p7 unit 30 -->

2) Lien d'application vers librknn_api_android.so implémenté par HIDL sur la plate-forme Android.

<!-- source EN p7 unit 31 -->

Les appareils Android qui doivent passer le test CTS/VTS doivent utiliser l'API RKNN implémentée sur la base de la plate-forme Android HIDL (librknn_api_android.so n'inclut pas la multiplication de matrice et les fonctions d'opérateur personnalisées). Si le dispositif n'a pas besoin de passer le test CTS/VTS, il est recommandé d'utiliser directement librknnrt.so (y compris la multiplication matricielle et les fonctions d'opérateur personnalisées). Le lien vers chaque processus d'appel d'interface est plus court et peut fournir de meilleures performances.

<!-- source EN p7 unit 32 -->

Le code de l'API RKNN implémenté en utilisant Android HIDL est situé dans le répertoire fournisseur/rockchip/hardware/interfaces/réseaux neuronaux du RK3562/RK3566/RK3568/RK3576/RK3588 Système Android SDK. Après la compilation du système Android, une série de fichiers de bibliothèque liés à RKNPU sera générée (pour le développement d'applications, vous devez seulement lier et utiliser librknn_api_android.so ), comme indiqué ci-dessous:

<!-- source EN p7 unit 33 -->

```text
/vendor/lib/librknn_api_android.so
/vendor/lib/librknnhal_bridge.rockchip.so
/vendor/lib64/librknn_api_android.so
/vendor/lib64/librknnhal_bridge.rockchip.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0-adapter-helper.so
/vendor/lib64/hw/rockchip.hardware.neuralnetworks@1.0-impl.so
/vendor/bin/hw/rockchip.hardware.neuralnetworks@1.0-service
```

<!-- source EN p7 unit 34 -->

L'utilisateur peut aussi utiliser la commande suivante pour recompiler et générer la bibliothèque ci-dessus séparément.

<!-- source EN p7 unit 35 -->

```c
mmm vendor/rockchip/hardware/interfaces/neuralnetworks/ -j8
```

<!-- source EN p7 unit 36 -->

### 2.3 Plateforme RK2118 {#23-rk2118-platform}

<!-- source EN p7 unit 37 -->

Pour la plate-forme matérielle RK2118, le fichier de bibliothèque d'exécution RKNPU est situé dans le SDK système du RK2118, veuillez consulter la section "Préparer RK2118 SDK" dans "RKNN3_RK2118_Quick_Start.pdf".

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
