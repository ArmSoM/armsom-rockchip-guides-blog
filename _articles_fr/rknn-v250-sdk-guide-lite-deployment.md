---
title: RKNN2 SDK V2.5.0 · Toolkit Lite2 Python déploiement
description: RKNN2 SDK V2.5.0 · Toolkit Déploiement de Lite2 Python · Série complète de guides de développement
excerpt: Déploiement de la boîte à outils Lite2 Python
translation_key: rknn-v250-sdk-guide-lite-deployment
slug: rknn-v250-sdk-guide-lite-deployment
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

**RKNN2 SDK V2.5.0 · 10/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

[9. Déploiement avec l’API C et génération de code](/fr/articles/rknn-v250-sdk-guide-c-deployment/)

**Toolkit Lite2 Déploiement de Python**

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

## 3.3 Déploiement de Python de la boîte à outils {#33-toolkit-lite-python-deployment}

RKNN-Toolkit Lite2 fournit aux utilisateurs une interface Python pour l'inférence de modèles côté carte, ce qui permet aux utilisateurs d'utiliser le langage Python pour le développement d'applications AI.

Remarque : Avant d'utiliser RKNN-Toolkit Lite2 pour développer des applications d'IA, vous devez convertir les modèles exportés par chaque cadre d'apprentissage profond en modèles RKNN via RKNN-Toolkit2. Veuillez consulter le chapitre 2.1 pour connaître les méthodes de conversion détaillées du modèle.

### 3.3.1 Environnement et installation des temps de fonctionnement {#331-runtime-environment-and-installation}

RKNN-Toolkit Lite2 fonctionne sur le tableau de développement. Les plateformes matérielles, les systèmes d'exploitation, les versions Python et les bibliothèques dépendantes sont tributaires du paquet de version RKNN-Toolkit Lite2 de la version correspondante. Pour la portée spécifique de support, reportez-vous au chapitre "Versions et plateformes applicables" dans -04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0.

RKNN-Toolkit Lite2 est installé à travers un paquet Python Wheel. Le SDK fournit des paquets d'installation pour les plateformes correspondantes et les versions Python, situés dans le répertoire rknn-toolkit- lite2/packages. Vous pouvez sélectionner la roue correspondante selon la version Python de la carte de développement et compléter l'installation avec pip3 install . Par exemple:

```text
pip3 install rknn_toolkit_lite2-x.y.z-cpxx-cpxx-linux_aarch64.whl
```

Avant l'installation, assurez-vous que la carte de développement est déjà équipée de Python, pip et l'environnement de dépendance connexe. Pour les étapes d'installation complètes et les instructions de dépendance, reportez-vous au chapitre "Installation et déploiement de l'environnement" dans -04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0.

### 3.3.2 Processus de déploiement de base {#332-basic-deployment-process}

RKNN-Toolkit Lite2 utilise l'objet RKNNLite comme entrée principale de l'API Python. Le processus de déploiement à bord est typique comme suit :

```text
Create RKNNLite object
      ↓
  load_rknn()
      ↓
 init_runtime()
      ↓
Prepare input and complete pre-processing
      ↓
  inference()
      ↓
  Process inference results
      ↓
  release()
```

Les principales interfaces correspondantes comprennent:

RKNNLite() : créer un objet RKNN-Toolkit Lite2;

load_rknn() : charger le modèle RKNN;

init_runtime() : initialiser l'environnement Runtime;

inférence() : données d'entrée d'alimentation et inférence de modèle d'exécution;

release() : relâche l'objet RKNNLite et les ressources connexes.

Avant d'appeler inference() , l'application doit terminer la lecture des données et le prétraitement selon les exigences d'entrée du modèle; une fois l'inférence terminée, le post-traitement, par exemple, de classification ou de détection, est effectué selon le type de modèle.

### 3.3.3 Interfaces de fonctions principales {#333-main-function-interfaces}

Outre le processus de déploiement de base du modèle, RKNN-Toolkit Lite2 fournit des interfaces pour la recherche d'informations sur les temps d'exécution et les plateformes supportées. Les interfaces communes sont les suivantes:

| Interface | Fonction |
| --- | --- |
| RKNNLite() | Créer un objet RKNNLite, avec une connexion configurable |
| load_rknn() | Charger un modèle RKNN |
| init_runtime() | Initialiser l'environnement de Runtime requis pour l'inférence du modèle |
| inférence() | Exécutez l'inférence du modèle et retournez les résultats |
| get_sdk_version() | Interrogez les versions du Runtime, du pilote et du modèle |
| list_support_target_platform() | Interroger les plateformes de puces cibles prises en charge par le modèle RKNN |
| libération() | Ressources pour les délais de publication |

init_runtime() peut configurer le mode de travail du noyau NPU en fonction de la plate-forme prise en charge; inference() accepte les entrées de modèle comme une liste d'objets ndarray et permet de spécifier la mise en page des données au besoin. Pour les valeurs de paramètre, les restrictions d'utilisation et les conventions de valeur de retour, référez-vous aux descriptions d'interface dans -04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0.

### 3.3.4 Exemple de référence {#334-reference-example}

Voici un exemple d'inférence de base de RKNN-Toolkit Lite2, qui montre le processus d'appel complet de la création de l'objet RKNNLite, du chargement du modèle RKNN, de l'initialisation du temps d'exécution, de l'inférence en cours et de la libération des ressources. Dans l'exemple, input_data représente les données d'entrée qui ont déjà été pré-traitées selon les exigences du modèle.

```text
rknn_lite = RKNNLite(verbose=True)

# 1. Load RKNN model
ret = rknn_lite.load_rknn('./model.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

# 2. Initialize Runtime
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)

# 3. Run inference
outputs = rknn_lite.inference(inputs=[input_data])

# 4. Post-process outputs according to the model type
# ...

# 5. Release resources
rknn_lite.release()
```

Le répertoire examples/inference_with_lite du SDK fournit également un exemple complet de classification d'images basé sur ResNet18. Après avoir déployé l'exemple, le modèle RKNN et les données de test dans une carte de développement avec RKNN-Toolkit Lite2 installé, vous pouvez entrer le répertoire exemple et exécuter:

```text
cd examples/inference_with_lite
python3 test.py
```

Cet exemple couvre le prétraitement des entrées, l'inférence de modèle et le traitement des résultats de classement Top-5, et peut être utilisé comme référence pour le développement réel d'applications. Pour les paramètres, valeurs de retour et restrictions d'utilisation des interfaces telles que RKNNLite , load_rknn() , init_runtime() , inference() , et release() , se référer à -04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0.

{% endraw %}
