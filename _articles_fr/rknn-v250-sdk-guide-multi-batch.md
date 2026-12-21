---
title: RKNN2 SDK V2.5.0 · Inférence multi-lots
description: RKNN2 SDK V2.5.0 · Inférence multi-bateaux · Série complète de guides de développement
excerpt: Inférence multi-lots
translation_key: rknn-v250-sdk-guide-multi-batch
slug: rknn-v250-sdk-guide-multi-batch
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

**RKNN2 SDK V2.5.0 · 14/22**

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

** Inférence multi-lots**

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.4 Utilisation multi-lots {#414-multi-batch-usage}

#### 4.1.4.1 PRINCIPE MULTI-BATTRE {#4141-multi-batch-principle}

Il y a 3 cœurs à l'intérieur du NPU RK3588 et 2 cœurs à l'intérieur du NPU RK3576. Afin d'utiliser plus efficacement les performances multi-cœur, une fonction d'inférence multi-composants est fournie. Lorsque l'inférence multi-batches est activée, rknn_dup_context est appelé en interne pour copier le contexte ( rknn_dup_context copie uniquement l'Internal du contexte , et le Poids est réutilisé). Lorsque rknn_batch_size=2 , une copie est faite ; lorsque rknn_batch_size &gt;=3 , deux copies sont faites (au plus 3 cœurs fonctionnent en même temps, et seulement deux copies sont faites pour éviter les pertes de mémoire). Chaque contexte core_mask sera réglé à 0 pour permettre une programmation automatique à l'intérieur des multiples cœurs. Lorsque rknn_run() est exécuté, un pool de threads est créé en interne et 3 threads sont appelés en même temps pour effectuer une inférence sur les 3 contextes.

![Figure 4-7 Diagramme de principe interne multi-lots](/assets/images/rknn-v250/sdk-guide/en/p121-figure-01.webp)

Figure 4-7 Diagramme de principe interne multi-lots

#### 4.1.4.2 UTILISATION DES MULTI-BATCHEURS {#4142-multi-batch-usage}

L'utilisation de multi-lots est la suivante:

1. Activer les paramètres multi-lots sur Python :

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', rknn_batch_size=3)
```

Afin d'obtenir des performances optimales, il est recommandé que rknn_batch_size soit un multiple de 3 pour RK3588 et un multiple de 2 pour RK3576.

2. Il est recommandé d'utiliser l'interface à copie zéro

#### 4.1.4.3 INSTALLATIONS ET DÉTAILLAGES DES MULTI-BATTES {#4143-multi-batch-input-and-output-settings}

Lorsque la fonction multi-bateaux est activée, les tailles d'entrée et de sortie que l'on demande sont rknn_batch_size fois celles quand elle n'est pas activée. Chaque contexte interne calcule son propre décalage d'entrée, prend les données d'entrée pour inférence selon ce décalage d'entrée, puis calcule son propre décalage d'entrée, et écrit à sa propre sortie selon ce décalage d'entrée. En prenant le deuxième lot comme exemple, l'offset d'entrée est le input_size qui a été interrogé divisé par rknn_batch_size , et l'offset de sortie est le output_size qui a été interrogé divisé par rknn_batch_size .

![Figure 4-8 Diagramme de décalage de l'adresse d'entrée et de sortie interne multi-lots](/assets/images/rknn-v250/sdk-guide/en/p122-figure-01.webp)

Figure 4-8 Diagramme de décalage de l'adresse d'entrée et de sortie interne multi-lots

{% endraw %}
