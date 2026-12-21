---
title: RKNN2 SDK V2.5.0 · Développement du flux de travail et sélection de l'interface
description: RKNN2 SDK V2.5.0 · Choix du flux de travail et de l'interface de développement · Série complète de guides de développement
excerpt: Développement du flux de travail et sélection des interfaces
translation_key: rknn-v250-sdk-guide-workflow
slug: rknn-v250-sdk-guide-workflow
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

**RKNN2 SDK V2.5.0 · 3/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

**Processus de développement et sélection des interfaces**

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

## 1.3 Processus de développement et sélection des interfaces {#13-development-process-and-interface-selection}

### 1.3.1 Processus général d'élaboration de modèles {#131-general-model-development-process}

Les utilisateurs peuvent consulter le diagramme de flux suivant pour comprendre les étapes de développement du RKNN. Le processus est principalement divisé en 3 parties : conversion de modèle, évaluation de modèle, déploiement et fonctionnement à bord.

![Figure 1-5 Diagramme de flux de développement du RKNN](/assets/images/rknn-v250/sdk-guide/en/p025-figure-01.webp)

Figure 1-5 Diagramme de flux de développement du RKNN

## 1. Conversion du modèle : {#1-model-conversion}

À cette étape, le modèle d'apprentissage profond original est converti en format RKNN pour une inférence efficace sur les plateformes RKNPU. Cette étape comprend les 5 étapes suivantes :

a. Obtenir le modèle original : Obtenir ou former un modèle d'apprentissage profond. Il est recommandé d'utiliser des cadres généraux tels que ONNEX, PyTorch ou TensorFlow.

b. Configuration du modèle : Effectuez les configurations nécessaires dans RKNN-Toolkit2, telles que les paramètres de normalisation, les paramètres de quantification et la plateforme cible.

c. Chargement du modèle : Importez le modèle dans RKNN-Toolkit2 en utilisant l'interface de chargement appropriée, et sélectionnez l'interface de chargement correcte selon le cadre du modèle.

d. Construction de modèles : Construisez le modèle RKNN avec l'interface rknn.build(); vous pouvez choisir d'effectuer une quantification pour améliorer les performances d'inférence du modèle sur le matériel.

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. Exportation de modèle : Exportez le modèle RKNN en tant que fichier (format.rknn) avec l'interface rknn.export_rknn() pour un déploiement ultérieur.

Pour plus de détails, voir la section 2.1 Conversion générale du modèle.

**2.Évaluation du modèle:**

Le but principal de cette étape est d'évaluer les paramètres clés tels que la précision des résultats de l'inférence du modèle, la performance de l'inférence et l'utilisation de la mémoire. Les principales étapes de l'évaluation sont les suivantes :

a. Débogage de modèle connecté à un tableau : Utilisez Python pour se connecter à la plate-forme RKNPU pour exécuter une inférence sur le modèle et vérifier l'exactitude des résultats. Cette étape couvre le pré-traitement des données d'entrée et le post-traitement des résultats de sortie, afin de garantir que le modèle fonctionne correctement sur la carte.

b. Évaluation de l'exactitude : Utilisez l'interface rknn.accuracy_analysis() pour comparer les différences entre les résultats d'inférence du modèle quantisé et du modèle à point flottant, afin d'analyser les sources d'erreur de quantification.

c. Évaluation des performances : Utilisez l'interface rknn.eval_perf() pour analyser les performances d'inférence du modèle sur la plate-forme RKNPU, aidant ainsi les utilisateurs à optimiser la structure du modèle et à accélérer les performances d'inférence.

d. Évaluation de la mémoire : Utilisez l'interface rknn.eval_memory() pour comprendre l'utilisation de la mémoire du modèle sur la plate-forme RKNPU, aidant les utilisateurs à optimiser davantage la structure du modèle et à minimiser l'utilisation de la mémoire.

Pour plus de détails, voir les sections 2.3 Évaluation des modèles, 3.2 Déploiement de modèles généraux avec l'API C, et

3.3 Déploiement de Python de la boîte à outils.

**3. Déploiement et fonctionnement à bord :**

Cette étape couvre le déploiement et l'exécution du modèle. Il comprend généralement les étapes suivantes:

a. Initialisation du modèle : Chargez le modèle RKNN sur la plate-forme RKNPU et préparez-vous au pré-traitement.

b. Pré-traitement du modèle : Chargez les données à déduire sur la plate-forme RKNPU et préparez-vous à l'inférence.

c. Inférence du modèle : Effectuez l'opération d'inférence, en transmettant les données d'entrée au modèle et en obtenant les résultats de l'inférence.

d. Modèle post-traitement : Obtenir les résultats de l'inférence pour le post-traitement et transmettre les résultats après traitement au côté application.

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. Version du modèle : Après avoir terminé le processus d'inférence, relâchez les ressources du modèle afin que le modèle RKNN puisse être utilisé par d'autres tâches.

Pour plus de détails, voir la section 3.3 Déploiement de Python de la boîte à outils.

Ces trois étapes constituent le processus complet de développement du RKNN, assurant que les modèles d'intelligence artificielle peuvent être convertis, débogés, évalués et finalement déployés efficacement sur le RKNPU.

### 1.3.2 Sélection de l'interface {#132-interface-selection}

Le SDK RKNN2 fournit deux méthodes d'invocation embarquées; les utilisateurs choisissent selon le scénario:

| Méthode | Langue | Scénarios applicables |
| --- | --- | --- |
| Durée d'exécution de RKNN (API C) | C / C++ | Déploiement de la production, scénarios sensibles aux performances |
| RKNN-Toolkit Lite2 (API Python) | Python | Vérification rapide à bord, développement de prototypes |

Différences entre les deux:

Performances : L'API C offre les meilleures performances ; Toolkit Lite est légèrement plus faible en raison du surcoût de l'emballage Python.

Pratique de développement : Toolkit Lite est plus pratique (programmation Python, pas de compilation croisée requise); l'API C nécessite une compilation croisée et une intégration dans l'application embarquée.

Complètement des fonctionnalités : L'API C prend en charge l'ensemble des fonctionnalités avancées (copie zéro, multi-cœur NPU, interface de multiplication matricielle, forme dynamique, SRAM, chiffrement de modèle, etc.); Toolkit Lite cible une vérification rapide à bord et couvre moins de fonctionnalités avancées.

Suggestions de sélection :

Déploiement de production / scénarios sensibles aux performances : Utilisez l'API C, qui fournit des performances optimales et des fonctionnalités complètes, et prend en charge les fonctionnalités de sécurité telles que le déploiement de modèles chiffrés.

Vérification à bord / développement de prototypes: Utilisez Toolkit Lite; aucune compilation croisée n'est nécessaire, et avec le modèle converti .rknn, les résultats d'inférence peuvent être rapidement vérifiés sur le tableau.

Remarque : Pour une utilisation détaillée des deux interfaces, voir 3.2 Déployer des modèles généraux avec l'API C et 3.3 Toolkit Lite Python Deployment.

### 1.3.3 Éléments de conversion et de déploiement du modèle {#133-model-conversion-and-deployment-artifacts}

Les artefacts de déploiement générés après la conversion du modèle sont les suivants :

| Dossier/Annuaire | Descriptif |
| --- | --- |
| .rknn | Fichier modèle RKNN, contenant la structure du modèle et les poids |
| C++ exemple de déploiement (facultatif) | Produit par le paramètre cpp_gen_cfg de rknn.export_rknn() ou l'interface rknn.codegen(); il peut être utilisé pour tester les performances et vérifier la précision directement, et peut également être utilisé pour le développement secondaire |

Note : Le modèle exporté par RKNN2 est un fichier .rknn unique (structure du modèle et poids intégrés dans un seul). Pendant le déploiement, le modèle .rknn doit être transféré au panneau : le déploiement de l'API C le charge via rknn_init() et le déploiement de Toolkit Lite2 le charge via init() . Pour une description des artefacts dans les scénarios de déploiement de cryptage du modèle, voir le 4.2.2 Déploiement de chiffrement du modèle.

{% endraw %}
