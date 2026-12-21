---
title: RKNN2 SDK V2.5.0 · Dépannage de l'exactitude
description: RKNN2 SDK V2.5.0 · Dépannage de l'exactitude · Série complète de guides de développement
excerpt: Dépannage de l'exactitude
translation_key: rknn-v250-sdk-guide-accuracy
slug: rknn-v250-sdk-guide-accuracy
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

**RKNN2 SDK V2.5.0 · 19/22**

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

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

**Dépannage des problèmes d'exactitude**

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 5. Dépannage et optimisation {#5-troubleshooting-and-optimization}

## 5.1 Dépannage de l'exactitude {#51-accuracy-troubleshooting}

Le dépannage de la précision du modèle est généralement effectué à partir de deux aspects : le dépannage de la précision du simulateur et le dépannage de la précision de l'exécution côté carte. Les résultats corrects de l'inférence du simulateur sont la condition préalable pour une inférence correcte de l'exécution côté carte. Il est donc essentiel de s'assurer d'abord que les résultats de l'inférence du simulateur sont corrects, puis de résoudre les problèmes de précision des temps d'exécution côté carte. Dans l'ensemble, suivez le flux de dépannage progressif du "simulateur FP16 précision → précision quantification du simulateur → précision liée au tableau → précision d'exécution", où la justesse de chaque étape précédente est la condition préalable à la justesse de l'étape suivante.

Par conséquent, ce chapitre fournit des suggestions et des solutions de dépannage pour les deux aspects du dépannage de précision du simulateur et du dépannage de précision de l'exécution. La figure suivante montre les étapes spécifiques de dépannage:

![Figure 5-1 L'étape de l'analyse de précision](/assets/images/rknn-v250/sdk-guide/en/p154-figure-01.webp)

Figure 5-1 L'étape de l'analyse de précision

Le dépannage de précision du simulateur est principalement divisé en deux sous-étapes : le dépannage de précision du simulateur FP16 et le dépannage de précision de quantification du simulateur (les boîtes de couleur foncée de la figure ci-dessus).

Le dépannage de la précision d'exécution est principalement divisé en deux sous-étapes : le dépannage de la précision de bord et le dépannage de la précision d'exécution (les boîtes de couleur claire dans la figure ci-dessus).

La distance de cosinus peut être utilisée comme critère de base pour juger de l'exactitude, mais l'impact final de la quantification sur l'exactitude doit encore être validé sur l'ensemble de données.

### 5.1.1 Dépannage des problèmes d'exactitude du simulateur {#511-simulator-accuracy-troubleshooting}

Les résultats corrects de l'inférence du simulateur sont la condition préalable à une inférence correcte de l'exécution côté carte, de sorte que la priorité doit être donnée à la justesse des résultats de l'inférence du simulateur.

L'inférence de simulation sur RKNN-Toolkit2 est divisée en inférence FP16 et en inférence quantification, selon que le modèle est quantifié ou non. Les résultats corrects de l'inférence FP16 sont la condition préalable pour obtenir des résultats corrects de l'inférence quantifiée. Par conséquent, lorsqu'il y a des problèmes de précision avec l'inférence quantique, vérifiez d'abord l'exactitude de l'inférence FP16, puis dépannez les problèmes de précision de l'inférence quantique.

#### 5.1.1.1 EXCURACITÉ DE SIMULATEUR FP16 {#5111-simulator-fp16-accuracy}

RKNPU ne supporte pas actuellement les calculs FP32, de sorte que le simulateur par défaut est utilisé pour le calcul FP16 lorsque la quantification n'est pas activée. Pour convertir le modèle original en modèle FP16 RKNN, utilisez l'interface rknn.build() avec le paramètre do_quantization set False. Ensuite, appelez rknn.init_runtime(target=None) et rknn.inference()interfaces pour l'inférence de simulation FP16 et pour obtenir les résultats de sortie.

Si la sortie d'inférence FP16 est incorrecte, les utilisateurs peuvent effectuer le dépannage suivant :

Erreur de configuration

Les informations de configuration du modèle sont principalement concentrées dans l'interface rknn.config(). En même temps, il y a aussi une petite quantité d'informations de configuration dans d'autres API qui peuvent affecter la précision de FP16. Les principaux paramètres sont les suivants:

mean_values / std_values : Paramètres de normalisation du modèle. En général, le fonctionnement de normalisation des entrées du modèle original est mis en œuvre dans le prétraitement des entrées du modèle. Toutefois, pour les modèles RKNN pendant l'inférence, cette opération de normalisation peut être incluse (lorsque la quantification est activée, l'ensemble de données de correction de la quantisation sera normalisé en premier). Par conséquent, lorsque le modèle original a une étape de normalisation, assurez-vous que ces paramètres sont conformes aux paramètres de normalisation utilisés dans le modèle original.

input_size_list : Si les informations de forme de nœud d'entrée des interfaces rknn.load_tensorflow(), rknn.load_pytorch() et rknn.load_onnx() sont configurées incorrectement, cela entraînera des résultats d'inférence incorrects.

entrées / sorties : Si les noms de nœuds d'entrée et de sortie des interfaces rknn.load_tensorflow() et rknn.load_onnx() sont configurés incorrectement, cela entraînera des résultats d'inférence incorrects.

paramètres de l'interface d'inférence : Les paramètres d'entrée pour l'interface rknn.inference() comprennent principalement les entrées et data_format.

Généralement dans l'environnement Python, les données image sont lues en utilisant cv2.imread(). Dans ce cas, il est important de noter que le format d'image lu par cv2.imread() est BGR. Si l'entrée du modèle original est BGR (comme dans la plupart des modèles caffe), il n'est pas nécessaire de régler l'ordre RGB. Cependant, si l'entrée du modèle original est RGB, les utilisateurs doivent utiliser cv2.cvtColor(img, cv2.COLOR_BGR2RGB) pour convertir les données d'image en RGB. De plus, les dimensions de forme de l'image lue par cv2.imread() sont de 3 dimensions, mais la forme d'entrée de la plupart des modèles est de 4 dimensions. Par conséquent, les utilisateurs doivent utiliser np.expand_dims(img, 0) pour étendre la forme d'entrée à 4 dimensions avant de la passer à l'interface rknn.inference(). La mise en page de l'image lue par cv2.imread() est NHWC, et la valeur par défaut de data_format est également NHWC, donc il n'est pas nécessaire de définir le paramètre data_format.

Si les données d'entrée du modèle ne sont pas lues par cv2.imread(), il est nécessaire de connaître la disposition des données d'entrée et de définir correctement le paramètre data_format. De plus, assurez-vous que la forme des données d'entrée est conforme au modèle original. Si les données d'entrée sont des données d'image, assurez-vous que son ordre RGB est compatible avec le modèle original.

La vérification des configurations des paramètres est une étape cruciale et est la principale raison pour laquelle de nombreux utilisateurs rencontrent des résultats d'inférence FP16 incorrects. Les étapes spécifiques de dépannage sont les suivantes:

a. Effectuez l'inférence en utilisant le modèle original dans le cadre d'inférence original et enregistrez les résultats de l'inférence.

b. Utilisez le RKNN-Toolkit2 pour convertir et déduire le modèle original. Utilisez les mêmes données d'entrée que lors de l'étape précédente et définissez le mode d'inférence FP16 (ensemble do_quantization à False dans rknn.build()). De plus, le paramètre cible de rknn.init_runtime() est défini à None pour appeler le simulateur RKNN-Toolkit2 pour l'inférence, et enregistrer les résultats de l'inférence.

c. Comparez les résultats des deux inférences. Si les résultats sont relativement cohérents (la distance de lacosine peut être utilisée pour juger de la cohérence), elle indique que les configurations ci-dessus sont correctes.

d. Si les résultats sont incohérents, vérifiez si les paramètres ci-dessus sont corrects.

Si les configurations des paramètres ci-dessus sont correctes et que les résultats sont toujours incohérents, cela peut être dû à des tenseurs dans le modèle dépassant la plage d'expression FP16.

Dépassant la plage d'expression FP16

Lorsque convertis de FP32 en FP16, les tenseurs intermédiaires du modèle peuvent rencontrer des problèmes de débordement. Comme le type de données typique pour l'inférence du modèle est FP32, si les tenseurs du modèle pendant l'inférence ont des valeurs dépassant la plage d'expression FP16 (-65504=65504), le tenseur débordera, ce qui entraînera des résultats anormaux d'inférence du modèle.

Pour les problèmes de débordement, les utilisateurs peuvent utiliser l'interface rknn.accuracy_analysis(..., cible=None) (voir l'analyse de précision du modèle) pour l'analyse de précision du simulateur FP16. Si la colonne entière ou la colonne unique de simulator_error dans les résultats d'analyse a une valeur anormale (si des mots comme « inf » apparaissent), un dépassement de FP16 peut se produire. Dans ce cas, les utilisateurs peuvent essayer de modifier la structure du modèle pour s'assurer que tous les tenseurs du modèle ne débordent pas dans FP16 (comme ajouter des couches BN, etc.).

Si les configurations des paramètres ci-dessus sont correctes et qu'il n'y a pas de dépassement FP16, mais que les résultats sont toujours incohérents, il peut s'agir d'un problème avec l'implémentation interne du simulateur. Veuillez fournir le fichier de reproduction du modèle à l'équipe NPU Rockchip pour analyse et résolution.

#### 5.1.1.2 ACCURACITÉ DE QUANTISATION DES SIMULATEURS {#5112-simulator-quantization-accuracy}

Après avoir exclu les problèmes de précision FP16, le modèle peut être quantifié (lorsqu'il utilise l'interface rknn.build(), défini le paramètre do_quantization à True), puis appelé l'interface rknn.accuracy_analysis(..., cible=None) (voir l'analyse de précision du modèle) pour effectuer l'analyse de précision de la quantification du simulateur.

Si dans les résultats de l'analyse, les utilisateurs constatent que la précision de toute la colonne de simulator_error a chuté de façon significative, et aucun calque ne montre une diminution de précision particulièrement importante dans la colonne unique de simulator_error, étudier principalement dans les domaines suivants:

Erreurs de configuration

Comme pour les problèmes de configuration avec l'inférence FP16, les configurations incorrectes peuvent également entraîner des problèmes de précision de l'inférence quantifiée. Par conséquent, en s'assurant de la configuration correcte pour l'inférence FP16, il reste à vérifier les paramètres de configuration de quantification suivants.

quant_img_RGB2BGR: Indique s'il faut effectuer l'opération RGB2BGR lors du chargement des images de quantification, généralement utilisées pour les modèles caffe. Pour plus d'informations, reportez-vous à la description du paramètre quant_img_RGB2BGR. Ce paramètre doit être cohérent avec l'ordre des canaux des images utilisées pendant l'entraînement; une configuration incorrecte peut également entraîner une diminution considérable de la précision de quantification.

optimization_level : Le choix du niveau d'optimisation. La valeur par défaut est 3, ce qui signifie la priorité de vitesse. Dans ce cas, certaines règles d'optimisation qui sont bénéfiques pour les performances mais qui affectent légèrement la précision sont activées. La diminution de cette configuration (par exemple, la changer en 0) désactive ces règles d'optimisation.

dataset: Configuration de l'ensemble de données d'étalonnage de quantification pour l'interface rknn.build(), utilisée pour calculer les paramètres de quantification appropriés (échelle / zero_point) pour chaque tenseur pendant le processus de quantification. Si un ensemble de données d'étalonnage qui diffère sensiblement du scénario de déploiement réel est sélectionné, la précision peut être dégradée. De plus, avoir trop ou trop peu d'images de calibrage affectera également la précision (généralement 20~200 images sont choisies).

Pour vérifier les problèmes de configuration des paramètres de quantification, suivez généralement ces étapes :

a. Effectuez directement l'inférence de quantification, puis vérifiez les résultats de l'inférence et comparez-les avec les résultats de l'inférence du modèle original sous le cadre de l'inférence originale. Si la différence de résultats n'est pas très grande, on peut considérer que les paramètres quant_img_RGB2BGR et les paramètres de l'ensemble de données sont fondamentalement corrects.

b. Si la différence de résultats est encore évidente :

Si le format d'image d'entrée du modèle original est BGR (commun dans les modèles caffe), modifier quant_img_RGB2BGR en True. Quant à l'ordre RGB de l'entrée du modèle, il peut être effectivement déterminé à partir du code de traitement des données d'entrée lors de l'étape précédente de vérification de précision de l'inférence FP16.

Utilisez d'abord une seule image pour la quantification (en laissant une seule ligne dans dataset.txt), et utilisez également cette image pour l'inférence. Si la précision de cette image unique s'améliore considérablement, elle indique que l'ensemble de données d'étalonnage de quantification précédemment sélectionné était un mauvais choix, et que les images qui correspondent mieux au scénario de déploiement peuvent être ré-sélectionnées (si l'amélioration n'est pas évidente, il se peut que ce ne soit pas un problème avec l'ensemble de données).

Si une seule image a été utilisée à l'origine pour la quantification (il n'y a qu'une ligne dans dataset.txt), essayez d'utiliser plus d'images pour la quantification, qui peut être augmentée à environ 20~200 images.

Après les vérifications de configuration ci-dessus, il ne devrait pas y avoir de cas où les résultats de quantification sont complètement erronés. Si des résultats complètement erronés se produisent, veuillez vérifier à nouveau les configurations ci-dessus. Si la précision du modèle n'est toujours pas suffisante après avoir confirmé que les configurations sont correctes, essayez de modifier les configurations connexes telles que la méthode de quantification et l'algorithme.

Méthodes de quantification et algorithmes de quantification

Certains modèles sont intrinsèquement peu favorables à la quantification. Dans de tels cas, essayez de passer à différentes méthodes de quantification et algorithmes de quantification. Il existe principalement trois méthodes de quantification : couche, canal et groupe (le groupe n'est efficace que pour les couches linéaires, voir 2.2.1.3 Granularité quantification), qui peuvent être définies par le paramètre quantized_method dans l'interface rknn.config() (par défaut, canal). Il existe principalement quatre algorithmes de quantification : normal, kl_divergence, mmse et gdq (voir 2.2.3.2 Algorithmes de quantification interne), qui peuvent être définis par le paramètre quantized_algorithm dans l'interface rknn.config() (par défaut est normal). Les étapes sont les suivantes :

a. Si la méthode de quantification des couches a été utilisée à l'origine, passer à la méthode de quantification des canaux. En général, la précision de la méthode de quantification des canaux est beaucoup plus élevée que celle de la méthode de quantification des couches.

b. Si la méthode de quantification est déjà canalisée mais que la précision ne peut pas encore satisfaire aux exigences, changez l'algorithme de quantification de la normale à kl_divergence ou mmse. Cela augmentera considérablement le temps de quantification, mais offre une meilleure précision que la normale, alors que les performances d'exécution ne sont pas affectées.

Les caractéristiques des algorithmes de quantification et la quantité recommandée de données d'étalonnage sont résumées comme suit:

| Algorithme de quantification | Caractéristiques | Quantité recommandée de données d ' étalonnage |
| --- | --- | --- |
| normale (par défaut) | Calibrage classique, rapide | 20 ~ 100 images |
| kl_divergence | Bonne amélioration lorsque la distribution des caractéristiques est inégale, un peu plus longue que la normale | 20 ~ 100 images |
| mmse | Il est utile de rechercher la gamme de quantification, généralement plus précise, mais augmente considérablement le temps et la mémoire | 20 ~ 50 images |
| gdq | Seulement efficace sous w4a16 et w8a16, peut améliorer efficacement la précision de quantification du poids | Plus de 200 images |

Il est recommandé de commencer par la normale, puis d'essayer kl_divergence, mmse ou gdq si la précision est insatisfaisante; l'algorithme de quantification n'affecte que le stade de conversion du modèle et n'affecte pas les performances d'exécution à bord.

Si, après avoir utilisé les méthodes ci-dessus, la précision de toute la colonne de simulator_error dans les résultats d'analyse n'est toujours pas bonne, et que certaines couches de la colonne unique de simulator_error présentent une baisse de précision considérable, il se peut que la distribution de la valeur pondérale de ces couches soit faible, ce qui entraîne une diminution importante de la précision après quantification. Par exemple, lorsque la répartition du poids d'une couche Conv est très inégale, envisager d'utiliser la quantification hybride pour améliorer encore la précision du modèle. Les étapes sont les suivantes :

a. Utilisez d'abord l'interface d'analyse de précision pour analyser la précision, découvrir les couches qui provoquent la diminution de précision considérable, et enregistrer les noms de tenseur de sortie des couches correspondantes. (Notez que, parce que les erreurs accumulent couche par couche, plus une couche est antérieure, plus son impact sur la précision finale est grand. Par conséquent, ne considérez pas seulement la perte de précision dans la colonne unique de simulator_error, mais aussi la position de la couche dans le modèle.)

b. Utilisez la méthode de quantification hybride et écrivez les noms de tenseur obtenus à l'étape précédente dans le fichier de configuration de quantisation hybride (voir la Quantisation hybride).

c. Terminez les étapes de quantification hybride et testez la précision (l'interface d'analyse de précision peut continuer à être utilisée pour observer les changements de précision).

En général, la précision du modèle peut être améliorée après la quantification hybride. Si l'amélioration n'est pas évidente ou ne suffit pas, essayez d'appliquer la quantification hybride à plus de couches, mais cela entraînera également une diminution de la performance d'inférence. Par conséquent, les utilisateurs doivent équilibrer la précision et la vitesse lors de l'application de la quantification hybride. Une autre approche spéciale est que, lorsque l'Op avec la baisse de précision est dans le dernier calque, les utilisateurs peuvent également choisir de déplacer l'exécution de cette Op dans le post-traitement, ce qui évite également efficacement le problème de précision de ce calque.

QAT (Formation de la qualité-concept)

Si la précision est encore insuffisante après la quantification hybride, ou si la précision est suffisante mais que les performances ne peuvent pas satisfaire aux exigences en raison de la quantisation hybride, essayez d'utiliser une formation de quantification-connaissante pour reformer le modèle, et exportez le modèle avec des paramètres de quantification (p. ex., dans des formats onnx/pt/pb/tflite). Pour plus d'information sur la formation en quantification-connaissance, veuillez consulter la formation en quantisation-connaissance (QAT).

### 5.1.2 Dépannage des problèmes d'exactitude du temps de fonctionnement {#512-runtime-accuracy-troubleshooting}

Lorsque la précision du simulateur est normale, des résultats d'inférence anormales peuvent encore se produire lors du déploiement de l'API C côté carte. Il y a généralement trois raisons pour ce problème. La première est causée par un bogue dans le temps d'exécution du tableau. La seconde est une utilisation incorrecte de l'API C RKNPU2 lors de la programmation de l'interface. La troisième est un pré-traitement incorrect ou un post-traitement du modèle.

Lors de la rencontre de tels problèmes, les utilisateurs peuvent d'abord utiliser la fonction connectée au tableau pour vérifier rapidement si elle est causée par un bug dans l'exécution du tableau. S'il n'y a pas de problème avec le tableau connecté, alors vérifiez le problème de déploiement de l'API C.

#### 5.1.2.1 ACCURACITÉ DU CONSEIL D'ADMINISTRATION {#5121-board-connected-accuracy}

1. Après avoir configuré l'environnement de débogage connecté à la carte (voir Configuration de l'environnement des périphériques NPU pour la configuration de l'environnement), connectez la carte à l'ordinateur via USB, puis utilisez RKNN-Toolkit2 pour effectuer une inférence connectée à la carte (définissez le paramètre cible de rknn.init_runtime(), tel que cible='rk3566'), et vérifiez si les résultats de l'inférence sont approximativement corrects (parce que le simulateur ne simule pas strictement le matériel NPU, les résultats peuvent ne pas être entièrement cohérents avec le simulateur).

2. Si les résultats de l'inférence dans les étapes ci-dessus sont significativement différents des résultats de l'inférence du simulateur, on peut d'abord déterminer qu'il y a un bug dans l'exécution du tableau. Dans ce cas, les utilisateurs peuvent utiliser l'interface d'analyse de précision (voir l'analyse de précision du modèle) pour effectuer une analyse de précision liée à la carte (utiliser l'interface rknn.accuracy_analysis() et définir le paramètre cible, tel que cible='rk3566'). Une fois l'analyse de précision terminée, les résultats d'analyse de chaque couche seront produits.

3. Vérifiez la colonne single_sim de runtime_error dans les résultats d'analyse. Si sa distance cosine est faible ou qu'elle est élevée (en jaune ou en rouge), ce qui entraîne une différence croissante entre la colonne entière de runtime_error et la colonne entière de simulator_error, il est possible que l'exécution ait une perte de précision ou des anomalies lors de la mise en œuvre de cette couche. Dans ce cas, les résultats d'analyse et les modèles reproduits peuvent être remis à l'équipe de l'unité NPU Rockchip pour réparation.

#### 5.1.2.2 EXCURACITÉ DU RONTIME {#5122-runtime-accuracy}

S'il n'y a pas de problème avec la précision liée au tableau, mais que la précision reste problématique, le problème peut être dans le code C/C++ lui-même que l'utilisateur utilise pour appeler l'API RKNN C pour la programmation. Dans ce cas, l'utilisateur doit vérifier avec soin si la configuration de l'interface de l'API RKNN C est correcte et si les flux de prétraitement et de posttraitement du modèle sont corrects (ils doivent être entièrement compatibles avec les flux du côté simulateur). Les utilisateurs peuvent vérifier en suivant ces étapes :

**1. Vérifier la configuration et les données d'entrée**

Vérifiez si l'entrée de l'API C est configurée correctement. Par exemple, si RKNN-Toolkit2 a déjà configuré la moyenne et la variance lors de la conversion du modèle RKNN, aucune normalisation n'est nécessaire dans le code C/C++. Pour l'entrée à 3 canaux, l'ordre du canal est compatible avec le canal d'entrée défini lors de la formation du modèle; pour les formes d'entrée à 4 dimensions, fmt=NHWC; pour l'entrée non à 4 dimensions, fmt=UNDEFINED. Si les utilisateurs utilisent l'API générale, la taille du tampon d'entrée est égale au nombre d'éléments de tenseur d'entrée * au nombre d'octets de chaque élément. Si les utilisateurs utilisent l'API à copie zéro, consultez la section 3.1.6 Interface RKNN Runtime Zero- Copy pour la taille de la mémoire et le format de données d'entrée créé par l'interface rknn_create_mem.

Après avoir confirmé que la configuration est correcte, les utilisateurs doivent vérifier les données de la couche d'entrée. Les utilisateurs peuvent définir RKNN_LOG_LEVEL=5 avant d'exécuter l'application, puis exécuter l'application. Les résultats couche par couche pendant l'inférence seront enregistrés sous forme de fichiers numpy format dans le répertoire /data/promps (Android system) ou /userdata/promps (Linux system). Vérifiez si le fichier numpy contenant le champ InputOperator répond aux attentes. Si les utilisateurs utilisent l'API générale, c'est le résultat de la normalisation des entrées; si les utilisateurs utilisent l'API à copie zéro, c'est les données avant la normalisation.

**2. Vérifier la configuration et les données de sortie**

Après s'être assuré que l'entrée est correcte, vérifiez si la sortie dans le code est configurée correctement. Par exemple, si les utilisateurs utilisent l'API générale, lorsque want_float=1 est défini, la sortie est un résultat de type flot32; lorsque want_float=0 est défini, la sortie est un type de données quantisées ou de type flot16 (type de données non quantifiées). Si les utilisateurs utilisent l'API à copie zéro, consultez l'interface RKNN Runtime Zero-Copy pour la taille de la mémoire et le format de données d'entrée créé par l'interface rknn_create_mem().

Pour vérifier les données de la couche de sortie, de même, après la création des fichiers numpy couche par couche ci-dessus, ouvrez le fichier numpy contenant le champ OutputOperator et vérifiez si les données sont correctes. Si les résultats d'entrée sont confirmés comme étant corrects mais que la sortie est toujours erronée, l'exécution peut avoir un problème de traitement des types d'entrée/sortie spécifiques. Dans ce cas, transmettre les résultats d'analyse et un modèle de reproduction à l'équipe du NPU Rockchip pour réparation.

{% endraw %}
