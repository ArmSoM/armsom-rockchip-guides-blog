---
title: RKNN2 SDK V2.5.0 · Cohérence de la cache et inférence clairsemée
description: RKNN2 SDK V2.5.0 · Cohérence de cache et inférence clairsemée · Série complète de guides de développement
excerpt: Cohérence de la cache et inférence clairsemée
translation_key: rknn-v250-sdk-guide-cache-sparsity
slug: rknn-v250-sdk-guide-cache-sparsity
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

**RKNN2 SDK V2.5.0 · 16/22**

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

** Cohérence de la cache et inférence clairsemée**

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.6 Cohérence de la mémoire exécutable {#416-cacheable-memory-consistency}

Le problème de cohérence de la mémoire cache signifie que lorsque les périphériques CPU et NPU accèdent à la même mémoire avec le drapeau cache, le CPU cache les données dans le cache de données. Si les données de DDR auxquelles le NPU a accès ne sont pas compatibles avec le cache du CPU, cela causera des erreurs de lecture des données. Il est donc nécessaire d'appeler l'interface de cache de rafraîchissement pour s'assurer que les données de mémoire DDR auxquelles le CPU et le NPU accèdent sont cohérentes. Ce chapitre présente la direction des données synchronisées et la façon d'utiliser l'interface rknn_mem_sync pour rafraîchir le cache.

#### 4.1.6.1 DIRECTION DE LA SYNCHRONISATION DES MÉMOIRES CACHEABLES {#4161-direction-of-cacheable-memory-synchronization}

Lorsque le CPU écrit des données dans la mémoire cache, puis lorsque le NPU accède à la mémoire, il doit s'assurer que les données du cache du CPU sont synchronisées avec le DDR. La direction de synchronisation à ce moment est du processeur au périphérique NPU; lorsque le processeur termine l'écriture des données, le processeur commence à accéder à la mémoire. Lors de l'accès à la mémoire, assurez-vous que les données du DDR sont compatibles avec les données du cache CPU. Pour l'instant, la direction de synchronisation est du périphérique NPU au processeur. L'API RKNN C fournit le type de dénombrement rknn_mem_sync_mode pour indiquer la direction de synchronisation de mémoire cacheable. La structure des données est la suivante:

```text
/*
  The mode to sync cacheable rknn memory.
*/
typedef enum _rknn_mem_sync_mode {
RKNN_MEMORY_SYNC_TO_DEVICE = 0x1, /* the mode used for consistency of device access after CPU accesses
data. */
RKNN_MEMORY_SYNC_FROM_DEVICE = 0x2, /* the mode used for consistency of CPU access after device
accesses data. */
RKNN_MEMORY_SYNC_BIDIRECTIONAL =
  RKNN_MEMORY_SYNC_TO_DEVICE | RKNN_MEMORY_SYNC_FROM_DEVICE, /* the mode used for
consistency of data access
between device and CPU in both directions. */
} rknn_mem_sync_mode;
```

RKNN_MEMORY_SYNC_TO_DEVICE : Indique que la direction de synchronisation des données est du processeur au périphérique NPU

RKNN_MEMORY_SYNC_FROM_DEVICE : Indique que la direction de synchronisation des données est du périphérique NPU au processeur

RKNN_MEMORY_SYNC_BIDIRECTIONAL : Indique que les données sont synchronisées dans les deux sens entre le NPU et le CPU. Ce dénombrement peut être utilisé lorsque l'utilisateur n'est pas sûr de la direction des données synchronisées.

Pour clarifier la direction de synchronisation des données, il est recommandé d'utiliser le mode de rafraîchissement du cache CPU à sens unique pour éviter les pertes de performance causées par les actions de rafraîchissement du cache CPU redondantes.

#### 4.1.6.2 MÉMOIRE DE SYNCHRONIZE CACHEABLE {#4162-synchronizing-cacheable-memory}

Après avoir clarifié la direction de synchronisation des données, vous pouvez utiliser l'interface rknn_mem_sync pour synchroniser la mémoire cacheable. Le formulaire d'interface est le suivant:

```text
int rknn_mem_sync(rknn_context context, rknn_tensor_mem* mem, rknn_mem_sync_mode mode);
```

Parmi eux, le contexte (réglage à NULL par défaut sur les plateformes RV1103/RV1103B/RV1106/RV1106B), mem est le type de pointeur rknn_tensor_mem* retourné par l'interface rknn_create_mem, et le mode se réfère à la direction des données synchronisées.

### 4.1.7 Inférence de la marge de manœuvre du modèle {#417-model-sparse-inference}

Cette fonction est utilisée par le modèle Torch pour éparpiller automatiquement les poids du modèle pendant la phase d'entraînement et utiliser RKNN pour le raisonnement éparse, réduisant ainsi le temps de inférence du modèle. Actuellement, la fonction ne prend en charge que RK3576 et RK1126B.

#### 4.1.7.1 PRINCIPE DE LA SPARSITÉ {#4171-sparsity-principle}

Les poids du modèle sont esparsifiés (fixés à zéro) de manière définie par l'utilisateur pendant la phase d'entraînement. Les méthodes spécifiques comprennent la sparsification de direction d'entrée 4:2, la sparsification de direction de sortie 4:2, la sparsification d'entrée et de sortie 16:4, et la sparsification de sortie et d'entrée 16:4. Le principe de mise en œuvre de la sparsification de la direction d'entrée 4:2 est illustré à la figure 4-9: le long de la direction d'entrée des poids du modèle, deux des quatre valeurs consécutives sont sélectionnées et réglées à zéro. Notez que lorsque la direction spécifiée des poids du modèle n'est pas alignée à 4 points, une opération de rembourrage sera effectuée.

![Figure 4-9 4:2 Schéma de principe de la sparsité de direction d'entrée](/assets/images/rknn-v250/sdk-guide/en/p130-figure-01.webp)

Figure 4-9 4:2 Schéma de principe de la sparsité de direction d'entrée

Les descriptions des quatre méthodes de sparsification du poids sont présentées au tableau 4-8, où les directions d'entrée et de sortie se réfèrent aux directions des poids. Par exemple, pour une convolution 2 dimensions avec forme C out×C en×K h×K w, la direction d'entrée est C et la direction de sortie est C out. Pour les méthodes avec un taux de sparsité de 75%, le modèle pré-entraînement peut être soit un modèle non parsifié ou un modèle éparse. Il est recommandé d'utiliser un modèle à une seule direction comme modèle pré-entraînement, qui peut réduire la perte de précision après la sparsification.

Tableau 4-8 Description du modèle de sparsification du poids

| Méthode de sparsification | Taux de sparcité | Descriptif |
| --- | --- | --- |
| 4:2 Sparsification de la direction d'entrée | 50% | Sparsifier les poids le long de la direction d'entrée |
| 4 :2 Sparsification de la direction de sortie | 50% | Sparsifier les poids le long de la direction de sortie |
| 16:4 sparsification d'entrée et de sortie | 75% | D'abord parsify 4:2 dans la direction d'entrée, puis parsify 4:2 dans la direction de sortie |
| 16:4 sparsification de sortie et d'entrée | 75% | D'abord, saparify 4:2 dans la direction de sortie, puis saparify 4:2 dans la direction d'entrée |

#### 4.1.7.2 FORMATION DU MODÈLE D'ÉPARGNE {#4172-training-the-sparse-model}

1. Premièrement, assurez-vous que cuda est disponible et installez le paquet autosparsity pour la version Python correspondante

```text
pip install autosparsity-1.0-cp38-cp38m-linux_x86_64.whl
```

Le chemin de paquet d'installation de l'autosparsity est : https://github.com/airockchip/rknn-toolkit2/tree/master/autosparsity/packages

1. Prendre la sparsification direction 4:2 d'entrée de resnet50 dans la torchvision comme exemple pour effectuer l'entraînement de sparsification de poids

```text
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

if __name__ == "__main__":
  model = models.resnet50(pretrained=True).cuda()
  optimizer = None
  mode = 0
  sparsity_model(model, optimizer, mode)
  model.eval()
  x = torch.randn((1,3,224,224)).cuda()
  torch.onnx.export(
  model, x, 'resnet50.onnx', input_names=['inputs'], output_names=['outputs']
  )
```

Pour sparsifier un modèle personnalisé, il suffit d'ajouter la fonction sparsity_model avant l'entraînement du modèle. L'exemple de référence est le suivant:

```text
# insert model autosparsity code before training
    import torch
    import torchvision.models as models
    from autosparsity.sparsity import sparsity_model

    ...

    model = models.resnet34(pretrained=True).cuda()
    mode = 0
    sparsity_model(model, optimizer, mode)

# normal training
    x, y = DataLoader(args)
    for epoch in range(epochs):
        y_pred = model(x)
        loss = loss_func(y_pred, y)
        loss.backward()
        optimizer.step()
    ...
```

Note: La formation par manque de modèles Attention repose sur un modèle frontal bien formé. Par conséquent, avant d'effectuer une formation de sparsification, veuillez d'abord former un modèle avec une « bonne » précision, puis effectuer une formation de sparsification sur la base de ce modèle.

Les descriptions des paramètres de la fonction sparsity_model sont les suivantes:

Tableau 4-9 Description des paramètres de la fonction sparsity_model

| Paramètres | Descriptif |
| --- | --- |
| modèle | Modèle de formation original |

| Paramètres | Descriptif |
| --- | --- |
| optimiser | Optimisateur original, par défaut n'est pas |
| mode | Méthode de sparsification, valeurs optionnelles sont 0, 1, 2, 3, par défaut est 0: 4:2 sparsification direction d'entrée (50% sparsity rate) 1: 4:2 sparsification direction de sortie (50% sparsity rate) 2: 16:4 sparsification entrée et sortie (75% sparsity rate) 3: 16:4 sparsification sortie et entrée (75% sparsity rate) |
| verbe | Niveau de journal, les valeurs optionnelles sont 0, 1, 2, 3, par défaut est 2 0: Erreurs 1: Erreurs et Avertissements 2: Erreurs, avertissements et info |
| liste blanche | Liste des modules supportés par la sparsification, supportant 1d conv, 2d conv, 3d conv, linéaire, MultiheadAttention, par défaut est [torch.nn.Linear, torch.nn.Conv2d] |
| allowed_layer_names | Les noms de calques ont permis d'être sparsifiés. Lorsque configuré par l'utilisateur, seul les calques spécifiés seront sparsifiés, par défaut n'est None |
| disallowed_layer_names | Les noms de calques ne permettent pas d'être sparifiés. Lorsque l'utilisateur le configure, ces couches seront éparpillées, par défaut est [] |
| rapide | Set to True pour utiliser une méthode rapide pour calculer le masque, par défaut est False (la méthode de calcul du masque par défaut échoue pour certains modèles; si une erreur de sparsification est rapportée, essayez de définir ce paramètre à True) |

#### 4.1.7.3 UTILISATION DE L'INFERENCE PAR SPARSE RKNN {#4173-rknn-sparse-inference-usage}

La sparsification du modèle peut être activée ou désactivée par le paramètre "sparse_infer" de l'interface config() dans RKNN-Toolkit2. Les valeurs de paramètre correspondantes sont True/False , et la valeur par défaut est False . Le code de référence pour permettre une inférence faible est le suivant:

```text
rknn.config(target_platform=’rk3576’, sparse_infer=True)
```

Le code Python à inférence clairsemée complet se trouve à l'adresse suivante : https://github.com/airockchip/rknn-toolkit2/tree/master/autosparsity/examples

Lors du déploiement avec l'API C, utilisez d'abord RKNN-Toolkit2 pour définir le paramètre " sparse_infer " à True dans l'interface config() pour générer un modèle RKNN à inférence clairsemée, puis appelez le processus général d'interface de l'API ou le processus d'interface de l'API à copie zéro normalement.

Lorsque vous utilisez le code Python pour l'inférence, vous pouvez définir verbose=True lors de la construction de l'objet RKNN pour activer le journal qui imprime l'état de sparsification de chaque calque; lorsque vous utilisez l'API C pour l'inférence, définissez la variable d'environnement RKNN_LOG_LEVEL=4 pour activer le journal qui imprime l'état de sparsification de chaque calque. Les renseignements du journal sont les suivants :

![Figure 4-10 4:2 sparsification direction d'entrée Log d'impression Python](/assets/images/rknn-v250/sdk-guide/en/p132-figure-01.webp)

Figure 4-10 4:2 sparsification direction d'entrée Log d'impression Python

![Figure 4-11 4:2 sparsification de direction d'entrée C](/assets/images/rknn-v250/sdk-guide/en/p133-figure-01.webp)

Figure 4-11 4:2 sparsification de direction d'entrée C

Ici, SparseRation représente le taux de sparsité : la sparsification de direction d'entrée 4:2 correspond à 50% (IC), la sparsification de direction de sortie 4:2 correspond à 50% (OC), et la sparsification d'entrée et de sortie 16:4 et la sparsification de sortie 16:4 correspondent à 75%. 0% signifie qu'aucune sparsification n'a été effectuée.

#### 4.1.2.4 RESTRICTIONS DE L'INFÉRENCE RKNN {#4174-rknn-sparse-inference-restrictions}

L'inférence sparse est implémentée sur la base de l'architecture matérielle NPU. Limité par les spécifications matérielles, l'inférence clairsemée de RK3576 supporte actuellement seulement 2d Conv avec le paramètre de groupe défini à 1. Les autres restrictions sont les suivantes :

Tableau 4-10 RKNN restrictions à l'inférence clairsemée

|  | Nombre de chaînes | Type de données |
| --- | --- | --- |
| 4:2 Sparsification de la direction d'entrée | Entrée alignée 32, sortie alignée 32 | Seul Int8 est pris en charge, Float16 n'est pas pris en charge |
| 4 :2 Sparsification de la direction de sortie | Entrée alignée 32, sortie alignée 32 | Seul Int8 est pris en charge, Float16 n'est pas pris en charge |
| 16:4 sparsification d'entrée et de sortie | Entrée alignée 32, sortie alignée 32 | Seul Int8 est pris en charge, Float16 n'est pas pris en charge |
| 16:4 sparsification de sortie et d'entrée | Entrée alignée 32, sortie alignée 32 | Seul Int8 est pris en charge, Float16 n'est pas pris en charge |

{% endraw %}
