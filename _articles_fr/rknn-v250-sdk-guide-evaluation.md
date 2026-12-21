---
title: RKNN2 SDK V2.5.0 · Inférence, précision, performance et évaluation de la mémoire
description: RKNN2 SDK V2.5.0 · Inférence, précision, performance et évaluation de la mémoire · Série complète de guides de développement
excerpt: Inférence, précision, performance et évaluation de la mémoire
translation_key: rknn-v250-sdk-guide-evaluation
slug: rknn-v250-sdk-guide-evaluation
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

**RKNN2 SDK V2.5.0 · 6/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

**Inférence, précision, performance et évaluation de la mémoire**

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

## 2.3 Évaluation du modèle {#23-model-evaluation}

### 2.3.1 Infraction du modèle {#231-model-inferencing}

Une fois le modèle original converti en modèle RKNN, l'inférence peut être effectuée sur le simulateur ou sur le tableau de développement, et les résultats de l'inférence peuvent être post-traités pour vérifier s'ils sont corrects. Si les résultats de l'inférence sont incorrects, vous pouvez effectuer une analyse de précision sur le modèle quantifié et vérifier si les flux de prétraitement et de posttraitement sont corrects. Les principaux paramètres d'interface utilisés au stade de l'inférence du modèle sont décrits comme suit:

L'interface d'initialisation d'exécution rknn.init_runtime() prend les paramètres suivants:

cible: plate-forme matérielle cible. La valeur par défaut est None , et l'inférence est effectuée sur le simulateur. Pour obtenir les résultats réels de l'inférence embarquée, ce paramètre doit être réglé sur la plateforme correspondante (RK3562 / RK3566 / RK3568 / RK3588 / RK3576 / RV1103 / RV1103B / RV1106 / RV1106B / RV1126B).

device_id: numéro de périphérique. La valeur par défaut est None . Si la cible est définie, le seul périphérique est sélectionné pour l'inférence. Si l'ordinateur est connecté à plusieurs dispositifs pour une inférence de connexion à la carte, l'ID correspondant doit être spécifié. Si un périphérique est connecté au réseau via ADB pour inférence de modèle, l'utilisateur doit exécuter manuellement la commande adb connect [IP] pour se connecter au périphérique réseau d'abord et puis remplir le numéro de périphérique, généralement sous la forme de [IP] ou [IP:Port] . La commande adb de périphériques peut être utilisée pour lister tous les périphériques connectés.

perf_debug : si vous devez activer le mode de débogage pendant l'évaluation des performances. La valeur par défaut est Faux . Appeler l'interface rknn.val_perf() retourne la durée totale d'exécution du modèle. Lorsque True , le temps de fonctionnement de chaque calque peut être obtenu ; ce n'est pas supporté sur les plateformes RV1103, RV1103B, RV1106 et RV1106B.

eval_mem : entrer ou non en mode d'évaluation de la mémoire. La valeur par défaut est Faux . Après avoir défini True pour entrer le mode d'évaluation de la mémoire, l'interface rknn.eval_memory() peut être appelée pour obtenir l'utilisation de la mémoire du modèle à l'exécution.

L'interface d'inférence rknn.inference() prend les paramètres suivants:

inputs: liste des entrées à déduire, en format ndarray.

data_format: liste des mises en page des données d ' entrée, valable uniquement pour les entrées à quatre dimensions, dans le format < < NCHW > > ou < < NHWC > > . La valeur par défaut est None , ce qui signifie que la mise en page de toutes les entrées est NHWC .

Exemple de code :

```text
ret = rknn.init_runtime(target=platform, device_id='515e9b401c060c0b')

# Preprocess
image_src = cv2.imread(IMG_PATH)
img = preprocess(image_src)

# Inference
outputs = rknn.inference(inputs=[img])

# Postprocess
outputs = postprocess(outputs)
```

Notes : 1.Lorsque vous effectuez une inférence sur les plateformes RV1103 / RV1106, si l'erreur "E RKNN: n'a pas attribué fd, ret: -1, errno: 12" est rencontrée, vous pouvez exécuter RkLunch-stop.sh dans le terminal de la carte de développement pour fermer d'autres applications consommant de la mémoire avant d'effectuer une inférence connectée à la carte. La mise à jour de rknn_server vers la version 2.1.0 peut également atténuer ce problème.

2.Dans la version ARM64, rknn.init_runtime() n'a pas besoin de device_id

### 2.3.2 Analyse de l'exactitude du modèle {#232-model-accuracy-analysis}

S'il y a des problèmes avec les résultats d'inférence d'un modèle quantisé, vous pouvez utiliser l'interface rknn.accuracy_analysis() pour effectuer une analyse de précision et vérifier la précision de chaque couche d'opérateurs.

L'interface d'analyse de précision rknn.accuracy_analysis() prend les paramètres suivants:

inputs: liste des chemins de fichiers d'entrée (les formats incluent jpg , png , bmp et npy ).

output_dir: répertoire où les résultats d'analyse sont enregistrés, valeur par défaut ' ./snapshot '.

cible: plate-forme matérielle cible. La valeur par défaut est None , et le simulateur est utilisé pour l'analyse de précision. Si la cible est définie (RK3562 / RK3566 / RK3568 / RK3588 / RK3576 / RV1103 / RV1103B / RV1106 / RV1106B / RV1126B), les résultats de chaque couche au moment de l'exécution seront obtenus et une analyse de précision sera effectuée.

device_id: numéro de périphérique. La valeur par défaut est None . Si la cible est définie, le seul appareil est sélectionné pour l'analyse de précision. Si l'ordinateur est connecté à plusieurs appareils, l'ID correspondant doit être spécifié. Si un périphérique est connecté au réseau via ADB pour analyse de précision, l'utilisateur doit exécuter manuellement la commande adb connect [IP] pour se connecter au périphérique réseau d'abord et ensuite remplir le numéro de périphérique, généralement sous la forme de [IP] ou [IP]:[Port] .

Remarques :

1. L'analyse d'exactitude peut échouer parce que le modèle est trop grand et que la capacité de stockage du tableau de développement est insuffisante. Vous pouvez utiliser la commande df -h dans le terminal de la carte de développement pour confirmer la capacité de stockage. S'il n'y a pas suffisamment d'espace, veuillez supprimer les fichiers inutiles pour s'assurer que la partition correspondant à output_dir dispose d'un espace de stockage suffisant pour enregistrer les fichiers de résultat.

2.Après avoir chargé un modèle RKNN via rknn.load_rknn() , la fonction d'analyse de précision du modèle ne peut pas être utilisée car le modèle RKNN manque des informations d'origine du modèle.

3.Dans la version ARM64, rknn.accuracy_analysis() n'a pas besoin de device_id, et cette version ne supporte pas l'analyse de la précision sur un appareil connecté à un autre appareil via ADB.

Exemple de code :

```text
ret = rknn.accuracy_analysis(inputs=[img_path], target=platform, device_id='515e9b401c060c0b')
```

Les résultats de l'analyse de précision sont présentés dans la figure ci-dessous.

![Figure 2-8 Résultats de l'analyse de l'exactitude](/assets/images/rknn-v250/sdk-guide/en/p059-figure-01.webp)

Figure 2-8 Résultats de l'analyse de l'exactitude

Une analyse complète de la précision comprend les résultats d'analyse de la précision du simulateur et les résultats d'analyse de la précision à bord, et les résultats d'analyse de la précision à bord et au simulateur sont divisés en comparaison des résultats d'inférence de modèle entier et en comparaison des résultats d'inférence de couche par couche. Les détails sont les suivants :

simulator_error:

entier : la distance cosinus et la distance euclidienne entre le résultat du simulateur et le résultat doré de la couche d'entrée à la couche courante.

simple: lorsque la couche courante utilise l'entrée dorée, la distance cosinus et la distance euclidienne entre le résultat du simulateur et le résultat doré.

runtime_error:

entier: la distance cosinus et la distance euclidienne entre le résultat réel de l'inférence embarquée et le résultat doré de la couche d'entrée à la couche courante.

simple: lorsque la couche courante utilise l'entrée dorée, la distance cosinus et la distance euclidienne entre le résultat réel de l'inférence embarquée de la couche courante et le résultat doré.

### 2.3.3 Évaluation du rendement du modèle {#233-model-performance-evaluation}

L'interface rknn.eval_perf() produit les fréquences matérielles actuelles et obtient les résultats d'évaluation de performance du modèle. Le paramètre fix_freq indique s'il faut essayer de fixer la fréquence du matériel (y compris CPU/NPU/DRD). Définissez-le à True pour fixer la fréquence matérielle, sinon définissez-la à False ; la valeur par défaut est True . Si le paramètre perf_debug de rknn.init_runtime() est réglé à True pendant l'initialisation, la consommation de temps de chaque couche et la consommation totale de temps seront sorties; si elle est Faux, seule la consommation totale de temps sera sortie.

Remarque :

1.Les plateformes RV1103 / RV1103B / RV1106 / RV1106B ne prennent pas en charge le jeu perf_debug en mode True et ne peuvent que produire la consommation totale de temps du modèle.

Exemple de code :

```text
ret = rknn.init_runtime(target=platform, perf_debug=True)
perf_detail = rknn.eval_perf()
```

En prenant RK3588 comme exemple, les fréquences matérielles sortant après l'exécution de eval_perf sont les suivantes (les fréquences prises en charge par différents firmware peuvent varier). Depuis le CPU RK3588 a une architecture de cœur grande.LETTLE, la colonne de fréquence CPU affiche plusieurs valeurs de fréquences en KHz, tandis que les fréquences NPU et DDR sont toutes deux en Hz.

```text
CPU Current Frequency List:
  - 1800000
  - 2256000
  - 2304000
NPU Current Frequency List:
  - 1000000000
DDR Current Frequency List:
  - 2112000000
```

Les résultats de l'évaluation du rendement sont les suivants :

![Figure 2-9 Résultats de l'évaluation du rendement](/assets/images/rknn-v250/sdk-guide/en/p060-figure-01.webp)

Figure 2-9 Résultats de l'évaluation du rendement

Les champs des résultats de l'évaluation du rendement sont décrits dans le tableau suivant :

Tableau 2-2 Description des champs des résultats de l'évaluation du rendement

| Champ | Descriptif |
| --- | --- |
| ID | Numéro d'identification de l'opérateur |
| Optype | Type d'opérateur |
| Type de données | Type de données d'entrée |
| Objectif | Matériel sur lequel l'opérateur fonctionne (CPU/NPU/GPU) |
| Forme d'entrée | Forme de l'entrée |
| Forme de sortie | Forme de sortie |
| DRDCycles | Nombre de cycles d'horloges de lecture/écriture du DDR |
| NPUCycles | Nombre de cycles de calcul de l'horloge NPU |
| MaxCycles | Maximum des cycles de DDR et des cycles NPU |
| Heure(s) | Temps de calcul de l'opérateur (nous) |
| MacUsage(%) | Utilisation de la MAC |
| Charge de travail(0/1/2) | Charge des carottes 0/1/2 (plateforme RK3588 uniquement) |
| Charge de travail(0/1) | Charge des carottes 0/1 (plateforme RK3576 seulement) |
| Numéro de la tâche | Nombre de tâches NPU |
| RW(KB) | Nombre total de données lues et écrites (KO) |
| Nom complet | Nom complet de l'opérateur |
| Total des émissions de l'opérateur par période d'exécution(s) | Consommation totale de temps par cadre d'inférence du modèle |
| Total de la mémoire lire/écrire par taille de cadre (KB) | Consommation totale de bande passante par cadre d'inférence du modèle |
| Numéro d'appel | Nombre de fois où l'opérateur fonctionne dans un seul cadre |
| CPUTime(us) | Consommation totale de temps de l'opérateur sur le processeur dans un seul cadre |
| GPUTime(us) | Consommation totale de temps de l'opérateur sur le GPU dans un seul cadre |
| NPUTime(us) | Consommation totale de temps de l'opérateur sur le NPU dans un seul cadre |
| Temps total(us) | Consommation totale de temps de l'opérateur dans un seul cadre |
| Taux de temps(%) | Rapport entre la consommation totale de temps de l'opérateur dans un même cadre et la consommation totale de temps de l'encadrement unique |

### 2.3.4 Évaluation de la mémoire du modèle {#234-model-memory-evaluation}

L'interface rknn.eval_memory() peut obtenir les résultats de l'évaluation de la consommation de mémoire du modèle. Si le paramètre eval_mem de rknn.init_runtime() est réglé à True lors de l'initialisation, la consommation de mémoire de chaque partie sera sortie.

Exemple de code :

```text
ret = rknn.init_runtime(target=platform, eval_mem=True)
memory_detail = rknn.eval_memory()
```

Les résultats de l'évaluation de la mémoire sont les suivants :

```text
======================================================
      Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 8.67 MiB
  Internal Tensor Memory: 7.42 MiB
  Other Memory: 3.03 MiB
  Total Memory: 19.12 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 11.86 MiB
======================================================
```

Les champs des résultats de l'évaluation de la mémoire sont décrits comme suit :

Tableau 2-3 Description des champs dans les résultats de l'évaluation de la mémoire

| Champ | Descriptif |
| --- | --- |
| Mémoire de poids total | Utilisation de la mémoire des poids dans le modèle (MB) |
| Mémoire de tension interne totale | Utilisation de la mémoire des tenseurs intermédiaires du modèle (MB) |
| Autres mémoires | Autre utilisation de la mémoire (configuration, entrée et sortie de registre, par exemple) (MB) |
| Mémoire totale | Utilisation totale de la mémoire du modèle (MB) |

{% endraw %}
