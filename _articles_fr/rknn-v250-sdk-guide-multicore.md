---
title: RKNN2 SDK V2.5.0 · Configuration et performances multicore NPU
description: RKNN2 SDK V2.5.0 · Configuration et performances multicore NPU · Série complète de guides de développement
excerpt: Configuration et performances multicore NPU
translation_key: rknn-v250-sdk-guide-multicore
slug: rknn-v250-sdk-guide-multicore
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

**RKNN2 SDK V2.5.0 · 12/22**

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

** Configuration et performances multicore NPU**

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

### 4.1.2 Configuration NPU multi-corres {#412-npu-multi-core-configuration}

RK3588 fournit une puissance de calcul plus forte grâce à son NPU 3-core, et RK3576 grâce à son NPU 2-core. Cette section décrit en détail la méthode de configuration du NPU multi-core pour améliorer l'efficacité d'inférence des modèles.

Remarque : L'opération multi-cœur est adaptée aux réseaux avec de grandes charges de travail par couche. Pour les petits réseaux, l'amélioration est limitée et les performances peuvent même se dégrader en raison de la commutation entre les modes mono-core et multi-core (cette commutation nécessite une intervention du CPU).

#### 4.1.2.1 MÉTHODE DE CONFIGURATION DES OPÉRATIONS DE BASE MULTI {#4121-multi-core-operation-configuration-method}

Si vous utilisez Python comme langage de développement d'application, vous pouvez définir le noyau NPU pour le modèle à exécuter à travers le paramètre " core_mask " dans l'interface init_runtime() de RKNN-Toolkit2 ou RKNN-Toolkit Lite2. La description détaillée de ce paramètre est la suivante:

Tableau 4-6 Description du paramètre init_runtime interface core_mask

| Paramètre | Descriptif |
| --- | --- |
| core_mask | Ce paramètre est utilisé pour définir le noyau NPU du modèle à exécuter. Les valeurs disponibles et les descriptions correspondantes sont les suivantes : NPU_CORE_AUTO : mode de programmation automatique ; le modèle fonctionne automatiquement sur le noyau NPU actuellement en mode mono-core. NPU_CORE_0 : le modèle fonctionne sur NPU Core0. NPU_CORE_1 : le modèle fonctionne sur NPU Core1. NPU_CORE_2: le modèle fonctionne sur NPU Core2. NPU_CORE_0_1 : le modèle fonctionne simultanément sur NPU Core0 et NPU Core1. NPU_CORE_0_1_2 : le modèle fonctionne simultanément sur NPU Core0, Core1 et Core2. NPU_CORE_ALL : le nombre de cœurs NPU est automatiquement configuré selon la plate-forme. La valeur par défaut est NPU_CORE_AUTO. Note : Lors du réglage de ce paramètre sur RKNN-Toolkit Lite2, RKNNLite doit être préfixé à la valeur, par exemple RKNNLite.NPU_CORE_AUTO; lors du réglage de ce paramètre sur RKNN- Toolkit2, RKNN doit être préfixé à la valeur, par exemple RKNN.NPU_CORE_AUTO. |

Pour définir le noyau NPU avec RKNN-Toolkit2, le code de référence est le suivant:

```text
## Python
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn.init_runtime(target='rk3588', core_mask=RKNN.NPU_CORE_0)
if ret != 0:
    print('Init runtime environment failed!')
    exit(ret)
```

Pour définir le noyau NPU avec RKNN-Toolkit Lite2, le code de référence est le suivant:

```text
## Python
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_0)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
print('done')
```

Si vous utilisez C/C++ comme langage de développement d'application, vous pouvez appeler l'interface rknn_set_core_mask() pour définir le noyau NPU du modèle à exécuter. La description détaillée du paramètre core_mask de cette interface est la suivante:

Tableau 4-7 Description du paramètre rknn_set_core_mask interface core_mask

| Paramètre | Descriptif |
| --- | --- |
| core_mask | Ce paramètre est utilisé pour définir le noyau NPU du modèle à exécuter. Les valeurs disponibles et les descriptions correspondantes sont les suivantes : RKNN_NPU_CORE_AUTO : mode de programmation automatique ; le modèle fonctionne automatiquement sur le noyau NPU actuellement en mode mono-core. RKNN_NPU_CORE_0 : le modèle fonctionne sur NPU Core0. RKNN_NPU_CORE_1 : le modèle fonctionne sur NPU Core1. RKNN_NPU_CORE_2: le modèle fonctionne sur NPU Core2. RKNN_NPU_CORE_0_1 : le modèle fonctionne simultanément sur NPU Core0 et NPU Core1. RKNN_NPU_CORE_0_1_2 : le modèle fonctionne simultanément sur NPU Core0, Core1 et Core2. RKNN_NPU_CORE_ALL : le nombre de cœurs NPU est automatiquement configuré selon la plate-forme. |

Pour définir le noyau NPU du modèle à exécuter avec l'API C/C++, le code de référence est le suivant:

```text
// C++
// rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

#### 4.1.2.2 CONTRÔLE DU STATUT DE RÈGLES MULTI-CORE {#4122-check-multi-core-running-status}

Cette section décrit en détail l'effet lorsque le modèle RKNN fonctionne en mode multi-cœur.

Si vous utilisez RKNN-Toolkit2 connecté à une carte de développement pour l'inférence du modèle, vous devez définir le paramètre perf_debug à True lors de l'appel de l'interface rknn.init_runtime(), puis appeler l'interface rknn.eval_perf() pour imprimer les informations d'exécution de chaque calque. Le code de référence est le suivant:

```text
#Python
# Init runtime environment
ret = rknn.init_runtime(target='rk3588', device_id='29d5dd97766a5c27',
perf_debug=True)
if ret != 0:
    print('Init runtime environment failed!')
    exit(ret)

# Eval performance
rknn.eval_perf()
```

Si l'inférence du modèle est effectuée directement sur le tableau, vous devez définir RKNN_LOG_LEVEL à 4 ou plus avant de lancer l'application, et les informations de fonctionnement de chaque couche du modèle seront imprimées. La méthode de réglage est la suivante:

```text
# Python
# When using the Python interface provided by RKNN-Toolkit Lite2, simply set verbose to True when creating the RKNNLite object
rknnlite = RKNNLite(verbose=True)

# When using the C/C++ interface, the following environment variable must be set before running the binary program
export RKNN_LOG_LEVEL=4
```

En prenant le modèle de lenet comme exemple, après les paramètres ci-dessus, le terminal va imprimer un journal similaire à ce qui suit (pour la commodité de l'affichage, des champs tels que InputShape, OutputShape, Cycles DDR, Cycles NPU, Cycles Total, Time(us), MacUsage(%), Numéro de tâche, Numéro de lut, RW(kb), FullName ont été supprimés):

```text
ID OpType DataType Target WorkLoad(0/1/2)-ImproveTherical
1 InputOperator UINT8 CPU 100.0%/0.0%/0.0% - Up:0.0%
2 Conv UINT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
3 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
4 Conv INT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
5 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
6 ConvRelu INT8 NPU 48.1%/51.9%/0.0% - Up:48.1%
7 Conv INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
8 Softmax INT8 CPU 0.0%/0.0%/0.0% - Up:0.0%
9 OutputOperator FLOAT16 CPU 0.0%/0.0%/0.0% - Up:0.0%
Total Operator Elapsed Time(us): 591
Total Memory RW Amount(MB): 0
```

La colonne "WorkLoad(0/1/2)-ImproveTherical" dans l'information de fonctionnement de chaque couche du modèle est imprimée uniquement sur des NPU multi-cores. Il enregistre la répartition des tâches de chaque couche du modèle sur les cœurs NPU et l'amélioration théorique des performances. Par exemple, « 50.0%/50.0%/0.0% - Up:50.0% » signifie que le calcul de cette couche est attribué avec Core0 responsable de 50% et Core1 responsable de 50%; par rapport à l'opération mono-cœur, les performances de cette couche peuvent théoriquement être améliorées de 50%. Si les performances d'un certain calque n'ont pas été améliorées, comme "100,0%/0.0%/0.0% - Up:0.0%", les situations suivantes peuvent exister:

La charge de travail de cette couche est trop petite, plus petite que la granularité de l'allocation des tâches multicœur NPU, donc cette couche fonctionne sur un seul noyau;

Ce type d'opérateur n'implémente pas de segmentation des tâches multi-cœurs dans le pilote NPU, et il sera pris en charge dans les versions ultérieures. Les opérateurs qui supportent actuellement la segmentation des tâches multi-cœurs sont : Conv, ProfondeurConvolution, Add, Concat, Relu, Clip, Relu6, SeuilRelu, PRelu, LeakyRelu.

#### 4.1.2.3 TEMPS D'AMÉLIORATION DU RENDEMENT DE LA MULTI-CORE {#4123-multi-core-performance-improvement-tips}

Vous pouvez essayer les méthodes suivantes pour obtenir des performances de fonctionnement multi-cœur plus élevées:

Réglez la fréquence CPU/DDR/NPU à la plus haute

Reliure l'application au grand coeur du processeur

Reliure l'interruption NPU au grand coeur CPU correspondant ci-dessus

Les commandes de fréquence fixes correspondant à différents firmware sont différentes, veuillez vous référer au chapitre 5.2.1.1.

Prenez comme exemple la liaison de l'application au noyau CPU4. Pour les deux derniers points mentionnés ci-dessus, vous pouvez vous référer au script suivant:

```text
interrupts=$(cat /proc/interrupts | grep npu)
interrupts_array=($interrupts)

irq1=$(echo ${interrupts_array[0]} | awk -F ':' '{print $1}')
irq2=$(echo ${interrupts_array[14]} | awk -F ':' '{print $1}')
irq3=$(echo ${interrupts_array[28]} | awk -F ':' '{print $1}')

for irq in $irq1 $irq2 $irq3; do
 echo 4 > /proc/irq/$irq/smp_affinity_list
done

taskset 10 ./rknn_benchmark lenet.rknn "" 10 3 # The taskset mask value corresponding to CPU4 is 0x10
```

Le script ci-dessus effectuera les opérations suivantes:

Exécutez la commande cat /proc/interrupts \| grep npu, puis extrayez les trois numéros d’interruption en supprimant les deux-points.

Utilisez une boucle pour régler le smp_affinity_list de chaque numéro d'interruption à 4 (l'ID correspondant de CPU4 est 4)

Enfin exécutez le jeu de tâches 10 ./rknn_benchmark lenet.rknn "" 10 3 commande. Le paramètre de tasket correspondant à CPU4 est 10 (Pour une utilisation spécifique du tasket, veuillez vous référer à: https://man7.org/linux/man-pages/man1/taskset.1.html)

Grâce à l'opération ci-dessus, l'interruption NPU et l'application "rknn_benchmark" fonctionneront sur CPU4, ce qui peut éliminer le passage de cœur en hauteur du traitement d'interruption NPU.

{% endraw %}
