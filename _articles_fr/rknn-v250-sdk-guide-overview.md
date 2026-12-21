---
title: RKNN2 SDK V2.5.0 · Pile logicielle et concepts de base
description: RKNN2 SDK V2.5.0 · Pile logicielle et concepts de base · Série complète de guides de développement
excerpt: Pile logicielle et concepts de base
translation_key: rknn-v250-sdk-guide-overview
slug: rknn-v250-sdk-guide-overview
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

**RKNN2 SDK V2.5.0 · 1/22**

** Pile de logiciel et concepts de base**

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

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 1. Aperçu général et préparation du développement {#1-overview-and-development-preparation}

## 1.1 Aperçu du SDK RKNN2 {#11-rknn2-sdk-overview}

### 1.1.1 Positionnement du SDK et scénarios d'application typiques {#111-sdk-positioning-and-typical-application-scenarios}

#### 1.1.1.1 APERÇU DU STACK DE LOGEMENT RKNN {#1111-overview-of-the-rknn-software-stack}

La pile logicielle RKNN permet aux utilisateurs de déployer rapidement des modèles AI sur des puces Rockchip. Le cadre général est le suivant :

![Figure 1-1 Support logiciel RKNN](/assets/images/rknn-v250/sdk-guide/en/p010-figure-01.webp)

Figure 1-1 Support logiciel RKNN

Pour utiliser RKNPU, les utilisateurs doivent d'abord lancer l'outil RKNN-Toolkit2 sur l'ordinateur, convertir le modèle formé en un modèle de format RKNN, puis l'installer sur la carte de développement en utilisant l'API ou Python RKNN C.

#### 1.1.1.2 INTRODUCTION AUX CARACTÉRISTIQUES RKNN-TOOLKIT2 {#1112-introduction-to-rknn-toolkit2-features}

RKNN-Toolkit2 est une suite de développement qui permet aux utilisateurs de convertir, d'inférer et d'évaluer des modèles sur ordinateur. Le diagramme principal de la trousse d'outils RKNN2 est le suivant:

![Figure 1-2 Schéma logiciel RKNN-Toolkit2](/assets/images/rknn-v250/sdk-guide/en/p011-figure-01.webp)

Figure 1-2 Schéma logiciel RKNN-Toolkit2

La boîte à outils fournit une interface Python pratique pour exécuter les fonctions suivantes:

1. Conversion du modèle: Prise en charge de la conversion de PyTorch, ONX, TensorFlow, TensorFlow Lite, Caffe, DarkNet et d'autres modèles en modèles RKNN.

2. Fonctionnalité quantification: Supporter la quantification des modèles en points flottants dans les modèles en points fixes. Il prend également en charge la fonctionnalité de quantification mixte.

3. Inférence du modèle : Distribuer le modèle RKNN au dispositif NPU désigné pour l'inférence et obtenir les résultats de l'inférence; ou simuler le NPU sur l'ordinateur pour exécuter le modèle RKNN et obtenir les résultats de l'inférence.

4. Évaluation des performances et de la mémoire : distribue le modèle RKNN à un appareil NPU désigné pour évaluer les performances et l'utilisation de la mémoire du modèle lors de l'exécution sur le dispositif réel.

5. Analyse de précision de quantification : Cette fonction donnera la distance cosinusale et la distance euclidienne entre les résultats d'inférence de chaque couche de modèle quantifié et celui du modèle à point flottant, afin de faciliter l'analyse de la façon dont les erreurs de quantification se produisent et fournir des informations pour améliorer la précision du modèle de quantisation.

6. Chiffrement du modèle : chiffre le modèle RKNN en utilisant un schéma de chiffrement hybride de AES-256- CTR et RSA-OAEP pour protéger la propriété intellectuelle du modèle.

#### 1.1.1.3 INTRODUCTION AUX CARACTÉRISTIQUES RKNN DU RONTIME {#1113-introduction-to-rknn-runtime-features}

RKNN Runtime est responsable du chargement du modèle RKNN et appelle le pilote NPU pour déduire le modèle RKNN sur le NPU. Lors de l'insertion du modèle RKNN, trois processus sont impliqués : le pré-traitement des données brutes d'entrée, l'exécution du modèle sur le NPU et le post-traitement de la sortie. Selon le format d'entrée et la méthode de quantification du modèle, RKNN Runtime fournit deux flux de traitement : l'API générale et l'API à copie zéro.

Inférence générale de l'API : Fournit un ensemble simple et à faible obstacle d'APIs d'inférence qui sont faciles à utiliser. Le processus est illustré à la figure 1-3. La normalisation des données, la quantification, la conversion du format de mise en page et la déquantisation sont toutes effectuées sur le processeur, tandis que l'inférence du modèle est exécutée sur le NPU.

![Figure 1-3 Flux de traitement des données de l'API générale](/assets/images/rknn-v250/sdk-guide/en/p012-figure-01.webp)

Figure 1-3 Flux de traitement des données de l'API générale

Inférence API à copie zéro : Le processus est illustré à la figure 1-4. Il optimise le flux de traitement des données de l'API générale. La normalisation, la quantification et l'inférence du modèle sont toutes effectuées sur le NPU, tandis que la conversion du format de mise en page des données de la sortie du NPU et du processus de déquantisation sont exécutées sur le CPU ou le NPU. L'API à copie zéro est plus efficace que l'API générale dans le traitement du flux de données d'entrée. Il prend en charge les données circulant entre différents cœurs IP sans copie de données, réduisant ainsi la consommation de CPU et de bande passante DDR. Par exemple, les données obtenues par caméra ou par décodage peuvent être importées dans le NPU par copie zéro.

![Figure 1-4 Flux de traitement des données de l'API à copie zéro](/assets/images/rknn-v250/sdk-guide/en/p012-figure-02.webp)

Figure 1-4 Flux de traitement des données de l'API à copie zéro

Lorsque les données d'entrée de l'utilisateur ont seulement une adresse virtuelle, seule l'API générale peut être utilisée; lorsque les données d'entrée de l'utilisateur ont une adresse physique ou fd, les deux ensembles d'API peuvent être utilisés.

### 1.1.2 Plateformes matérielles et modes de déploiement pris en charge {#112-supported-hardware-platforms-and-deployment-modes}

Ce document s'applique aux plateformes matérielles suivantes:

RV1103, RV1103B, RV1106, RV1106B, RK2118, RK3562, RK3566 série, RK3568 série, RK3576, RK3588 série, RV1126B

Note: RK3566_RK3568 est utilisé pour indiquer la série RK3566/RK3568 dans ce document. RK3588 est utilisé pour indiquer la série RK3588/RK3588S dans ce document.

### 1.1.3 Termes, abréviations et conventions sur les documents {#113-terms-abbreviations-and-document-conventions}

Cette section décrit les termes et abréviations couramment utilisés dans le présent document.

Matériel et déploiement

Inférence liée au tableau : Le PC est connecté au tableau de développement via USB ; l'inférence est initiée par RKNN-Toolkit2 du côté PC et le modèle est exécuté sur le NPU du tableau de développement. Il est utilisé pour la vérification du modèle et l'analyse de précision.

Modèles et tensions

Modèle RKNN : Un fichier modèle qui fonctionne sur le RKNPU, avec l'extension .rknn.

Tenseur : Structure de données représentant des tableaux multidimensionnels, contenant la mémoire de données et les informations d'attribut (forme / dtype / layout, etc.).

Type de données (dtype): type de données des éléments de tenseur, tels que FP32 / FP16 / INT8 / UINT8.

Mise en page des données (mise en page) : L'arrangement d'un tenseur en mémoire, comme NCHW / NHWC / NC1HWC2.

NC1HWC2 : Un format de mise en page de mémoire optimisé par NPU qui stocke la dimension du canal en blocs pour améliorer l'efficacité d'accès au NPU. Le nombre de sous-canaux sur différentes plateformes est décrit dans la mise en page 3.1.2 NPU.

Quantification

Modèle quantifié : Un modèle fonctionnant avec des types de données à faible précision comme INT8; les paramètres d'échelle et zero_point sont nécessaires pour la quantification/déquantisation.

Modèle non quantifié : Modèle fonctionnant avec le type de données FP16; aucun paramètre de quantification n'est requis.

Conventions-documents

Les lignes commençant par # dans les blocs de code sont des commentaires.

Le contenu de &lt;&gt; est un support de position et doit être remplacé par des valeurs réelles.

Les noms de fonctions d'interface, les noms de paramètres et les noms de fichiers sont enveloppés dans les backticks (`) .

Pour les descriptions détaillées des paramètres de l'API impliqués dans ce document, se reporter au manuel de référence de l'API correspondant.

{% endraw %}
