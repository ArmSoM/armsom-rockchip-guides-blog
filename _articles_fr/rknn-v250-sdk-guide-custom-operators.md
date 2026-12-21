---
title: 'RKNN2 SDK V2.5.0 · Opérateurs personnalisés : API Python et C'
description: 'RKNN2 SDK V2.5.0 · Opérateurs personnalisés : API Python et C · Série complète de guides de développement'
excerpt: 'Opérateurs personnalisés : API Python et C'
translation_key: rknn-v250-sdk-guide-custom-operators
slug: rknn-v250-sdk-guide-custom-operators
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

**RKNN2 SDK V2.5.0 · 17/22**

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

** Opérateurs sur mesure : API Python et C**

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 4.2 Extensions et sécurité {#42-extensions-and-security}

### 4.2.1 Opérateurs sur mesure {#421-custom-operators}

#### 4.2.1.1 INTRODUCTION {#4211-introduction}

Le SDK RKNN fournit un mécanisme pour les opérateurs personnalisés, qui permet aux développeurs de définir et d'exécuter des opérateurs personnalisés dans l'étape d'inférence des modèles RKNN. En mettant en œuvre des opérateurs personnalisés, les développeurs peuvent étendre la fonctionnalité du modèle et optimiser pour le matériel spécifique (CPU ou GPU) pour faire plein usage des ressources matérielles et augmenter la vitesse de inférence. Parallèlement, le développement d'opérateurs personnalisés nécessite une compréhension approfondie des principes informatiques de l'apprentissage profond et des caractéristiques de la plateforme matérielle cible pour assurer la justesse et les performances. Actuellement, seuls les opérateurs personnalisés pour les modèles ONNX sont pris en charge.

Les opérateurs personnalisés RKNN comprennent principalement deux étapes principales:

Utilisez RKNN-Toolkit2 pour enregistrer les opérateurs personnalisés et exporter le modèle RKNN.

Écrivez l'implémentation de code C de l'opérateur personnalisé, et chargez, enregistrez et exécutez-le via l'API RKNN.

Le processus global est représenté par la figure suivante :

![Figure 4-12 Processus complet d'enregistrement des opérateurs personnalisés](/assets/images/rknn-v250/sdk-guide/en/p134-figure-01.webp)

Figure 4-12 Processus complet d'enregistrement des opérateurs personnalisés

#### 4.2.1.2 PROCESSUS GÉNÉRAL {#4212-overall-process}

##### 4.2.1.2.1 Utiliser RKNN-Toolkit2 pour enregistrer les opérateurs personnalisés et exporter des modèles RKNN {#42121-use-rknn-toolkit2-to-register-custom-operators-and-export-rknn-models}

1. Préparer le modèle onnx : Selon la spécification ONNX, l'utilisateur conçoit le type d'op, le nom, les attributs, le numéro d'entrée/sortie de l'opérateur personnalisé et insère l'opérateur dans la position du graphique topologique en onnx. L'utilisateur conçoit et exporte des modèles onnx en utilisant l'API fournie par le paquet onnx.

2. Implémentez la classe Python de l'opérateur personnalisé, qui comprend principalement deux interfaces de fonction : shape_infer() et compute(), et appelez rknn.reg_custom_op() pour enregistrer l'opérateur.

3. Si rknn.build() est exécuté avec succès, l'inférence peut être exécutée, sinon vous devez vérifier l'implémentation du code shape_infer() à l'étape 2. Alors lancez la simulation. Si les résultats de simulation sont corrects, vous pouvez appeler l'interface rknn.export_rknn() pour exporter le modèle RKNN. Sinon, vous devez vérifier le code compute() à l'étape 2.

##### 4.2.1.2.2 Mise en œuvre du code C de l'opérateur personnalisé, charger, enregistrer et exécuter via l'API RKNN. {#42122-c-code-implementation-of-the-custom-operator-load-register-and-execute-through-rknn-api}

1. Basé sur la classe rknn_custom_op de rknn_custom_op.h, écrivez l'implémentation du code C de l'opérateur personnalisé. Une fois l'écriture terminée, remplissez les informations de la classe rknn_custom_op.

2. Appelez rknn_register_custom_ops() pour enregistrer les informations de la classe rknn_custom_op.

3. Reportez-vous au processus de l'API générale ou de l'API à copie zéro pour construire et déduire le modèle. Vous pouvez activer la fonction de log et dump détaillée du modèle pour confirmer l'exactitude de l'implémentation de l'opérateur personnalisé.

##### 4.2.1.2.3 Utiliser le périphérique RKNN-Toolkit2 connecté à l'inférence ou à l'analyse de précision {#42123-use-rknn-toolkit2-device-connected-inference-or-accuracy-analysis}

Si l'utilisateur doit effectuer une analyse de précision connectée sur un modèle contenant un opérateur personnalisé, il doit compiler le code d'implémentation de la fonction callback de l'opérateur personnalisé dans .so, le placer dans le chemin spécifié, et redémarrer rknn_server. Pour plus de détails, voir le chapitre 4.2.4.4.

#### 4.2.1.3 PROCESSUS DE PYTHON {#4213-python-process}

Actuellement, seul le modèle onnx prend en charge les opérateurs personnalisés, permettant aux utilisateurs d'ajouter des opérateurs standard non-ONNX supportés par RKNN.

L'ajout d'un opérateur personnalisé standard non-ONNX est utilisé pour ajouter un nouvel opérateur qui n'existe pas dans la liste des opérateurs ONNX. En plus de satisfaire aux spécifications ONNX, l'opérateur doit également respecter les règles suivantes:

Le op_type de l'opérateur ne peut pas être le même que l'opérateur standard ONNX. Il est recommandé de commencer par le caractère "cst".

L'opérateur doit avoir une relation de connexion avec d'autres opérateurs, y compris la forme de chaque entrée/sortie, le type de données, etc.

Les attributs d'entrée de l'opérateur prennent en charge des valeurs uniques ou des tableaux de types bool, int32, float32 et int64.

La constante d'entrée de l'opérateur prend en charge les types bool, int32, float32 et int64. Ce type se réfère au type de données du modèle ONNX non quantifié.

Parce que l'opérateur standard non-ONNX n'est pas un opérateur standard dans le SPEC ONNX. Par conséquent, les utilisateurs doivent construire et exporter un modèle ONNX contenant l'opérateur standard non-ONNX via l'API ONNX ou l'API d'autres cadres.

Pour plus de commodité, une simple modification de la définition de Softmax est utilisée comme exemple pour construire un modèle ONNX contenant l'opérateur standard cstSoftmax non-ONNX. La méthode de modification est la suivante:

```text
import onnx

path="test_softmax.onnx"
model=onnx.load(path)

for node in model.graph.node:
  if node.op_type =="Softmax":
    node.op_type = "cstSoftmax"
    ... # Modify the attribute definition of cstSoftmax, etc
onnx.save(model, "./test_softmax_custom.onnx")
```

Après avoir construit un modèle onnx contenant des opérateurs personnalisés, vous pouvez utiliser Netron pour ouvrir le modèle ONNX et vérifier si l'opérateur personnalisé répond aux spécifications. Ensuite, vous pouvez implémenter la classe d'opérateur personnalisée, comme suit (en prenant Softmax comme exemple) :

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs
```

L'opérateur personnalisé doit être une classe Python.

La classe opérateur personnalisée doit contenir une variable de chaîne nommée op_type, qui est compatible avec le nom du type opérateur personnalisé dans l'ONNX.

La classe opérateur personnalisée doit contenir la fonction de membre shape_infer (self, noeud, in_shapes, in_dtypes). Le nom de la fonction et le nom du paramètre doivent être cohérents, sinon une erreur sera signalée. Cette fonction est utilisée pour l'inférence de forme des opérateurs personnalisés. Parmi les nœuds, on trouve l'objet de noeud d'opérateur d'ONNX, qui contient les attributs et les informations d'entrée et de sortie de l'opérateur personnalisé; in_shapes est l'information de forme de toutes les entrées de l'opérateur, le format est [shape_0, shape_1, ...], et le type de forme dans la liste est une liste; in_dtypes est l'information de dtype de toutes les entrées de l'opérateur, le format est [dtype_0, dtype_1, ...], et le type de dtype dans la liste est le dtype du numpy. De plus, cette fonction doit renvoyer toutes les informations de forme de sortie et dtype de l'opérateur, et le format est compatible avec in_shapes et in_dtypes.

La classe opérateur personnalisée doit contenir la fonction de calcul de membre (self, noeud, entrées), et le nom de la fonction et le nom du paramètre doivent être cohérents, sinon une erreur sera signalée. Cette fonction est utilisée pour l'inférence des opérateurs personnalisés. Parmi les nœuds, on trouve l'objet de noeud d'opérateur d'ONNX, qui contient les attributs et les informations d'entrée et de sortie de l'opérateur personnalisé; les entrées sont les données d'entrée de l'opérateur, et le format est [array_0, array_1, ...], et le type de dtype dans la liste est le ndarray de numpy. En outre, cette fonction doit renvoyer toutes les données de sortie de l'opérateur, dans le même format que les entrées.

Si l'opérateur personnalisé contient des attributs personnalisés, vous pouvez obtenir la valeur d'attribut de l'opérateur personnalisé à partir de rknn.api.custom_op import get_node_attr.

Après avoir complété la classe d'opérateur personnalisée, vous pouvez enregistrer la classe d'opérateur via rknn.reg_custom_op(). Après l'enregistrement, vous pouvez appeler rknn.build() pour convertir et générer le modèle RKNN. Les classes d'opérateurs personnalisés peuvent assurer des fonctions normales telles que la conversion et l'inférence de modèles. L'implémentation spécifique est la suivante (en prenant Softmax comme exemple) :

```text
from rknn.api import RKNN
# Create RKNN object
rknn = RKNN(verbose=True)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82], quant_img_RGB2BGR=True,
target_platform='rk3566')
print('done')

print('--> Register cstSoftmax op')
ret = rknn.reg_custom_op(cstSoftmax())
if ret != 0:
  print('Register cstSoftmax op failed!')
  exit(ret)
print('done')

print('--> Loading model')
ret = rknn.load_onnx(model='mobilenet_v2.onnx')
if ret != 0:
  print('Load model failed!')
  exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
if ret != 0:
  print('Build model failed!')
  exit(ret)
print('done')
```

rknn.reg_custom_op() doit être appelé entre rknn.config() et rknn.load_xxx().

#### 4.2.1.4 C DÉPLOIEMENT DE L'API {#4214-c-api-deployment}

Après avoir obtenu le modèle RKNN avec des opérateurs personnalisés, commencez à appeler l'API C pour le déploiement. Tout d'abord, la structure et l'interface des opérateurs personnalisés sont situées dans le fichier d'en-tête rknn_custom_op.h, et le programme de développement doit inclure ce fichier d'en-tête. Le processus d'enregistrement et d'utilisation des opérateurs personnalisés est illustré dans la figure ci-dessous:

![Figure 4-13 C Processus d'appel API pour l'enregistrement des opérateurs personnalisés](/assets/images/rknn-v250/sdk-guide/en/p138-figure-01.webp)

Figure 4-13 C Processus d'appel API pour l'enregistrement des opérateurs personnalisés

##### 4.2.1.4.1 Initialiser la structure de l'opérateur personnalisé {#42141-initialize-custom-operator-structure}

Après avoir créé le contexte rknn, les développeurs doivent créer la structure rknn_custom_op et définir des informations d'opérateur personnalisées. Les informations de l'exploitant comprennent les suivantes:

version: La version de l'opérateur.

cible: Le moteur d'exécution de l'opérateur, prend actuellement en charge CPU et GPU.

op_type: Le type d'opérateur, qui est le même que le type dans le modèle ONNX.

cl_kernel_name: Nom de la fonction cl_kernel du code OpenCL. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

cl_kernel_source: Le chemin complet du fichier .cl de l'opérateur personnalisé ou de la chaîne de noyau OpenCL. Lorsque cl_source_size=0, il représente le chemin complet du fichier .cl; lorsque cl_source_size&gt;0, il représente la chaîne de code du noyau OpenCL. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

cl_source_size: La taille de cl_kernel_source. Taille égale à 0 est un cas spécial, cela signifie que cl_kernel_source est le chemin.

cl_build_options: Options de compilation du noyau OpenCL, passées en chaîne. Doit être configuré lors de l'enregistrement d'un opérateur GPU.

init: optionnel, appelé une fois dans rknn_register_custom_ops.

prepar: optionnel, c'est une fonction de prétraitement de rappel. Chaque fois que rknn_run exécute des fonctions de callback prepare et calcule/compute_native, l'ordre d'exécution est préparé en premier, calcule/compute_native en dernier.

calcul : Doit être mis en œuvre, fonction de callback de calcul de l'opérateur, son entrée/sortie sont des données de format NCHW flot32 (onnx model si l'entrée/sortie est de type de données int64, il sera des données de format int64)

compute_native: réservé, veuillez définir NULL.

détruire : optionnel, exécuté une fois dans rknn_destory.

Les spécifications de définition des paramètres de la fonction callback init/prepare/compute sont les suivantes:

rknn_custom_op_context* op_ctx : informations contextuelles de la fonction callback op

Entrées rknn_custom_op_tensor* : données et informations de tenseur d'entrée op

uint32_t n_inputs: nombre d'entrées op

rknn_custom_op_tensor* sorties: op sortie tenseur données et informations

uint32_t n_outputs: nombre de sorties op

La fonction de callback destruct n'a qu'un seul paramètre : rknn_custom_op_context* op_ctx.

rknn_custom_op_context

Contient cible (dispositif de sauvegarde d'exécution), contexte GPU, contexte privé opérateur personnalisé et priv_data, dont priv_data est géré par le développeur (attribution, lecture, écriture et destruction). Le contexte GPU comprend les pointeurs cl_context, cl_command_queue et cl_kernel, qui peuvent être passés à conversion forcée de type pour obtenir l'objet OpenCL correspondant.

priv_data est un pointeur que l'utilisateur peut choisir de configurer ou non. L'utilisation habituelle est que l'utilisateur crée une ressource dans la fonction callback init(), pointe priv_data à l'adresse mémoire et s'applique dans la fonction callback prepar()/compute(), finalement dans détruire les ressources dans la fonction callback de destruction().

rknn_custom_op_tensor

Représente les informations de tenseur entrées/sorties, y compris le nom du tenseur, la forme, la taille, les paramètres de quantification, l'adresse de base virtuelle, fd, le décalage des données et d'autres informations.

L'utilisateur n'a pas besoin de créer la mémoire de saisie et de sortie de l'opérateur dans la fonction callback compute() . Les données correspondant à l'adresse virtuelle sont prêtes lors de la saisie de la fonction callback compute(). La formule de calcul de l'adresse virtuelle est l'adresse effective de Tensor=adresse de base virtuelle + offset de données. Le virt_addr du membre Mem représente l'adresse de base virtuelle, et le décalage du membre Mem représente le décalage des données (en octets). L'utilisateur peut lire l'adresse effective du tenseur d'entrée dans la fonction callback, qui pointe vers les données de sortie calculées par l'opérateur de calque précédent, et l'adresse effective du tenseur de sortie pour l'entrée qui sera envoyée à l'opérateur de calque suivant.

rknn_custom_op_attr

Le développeur obtient les informations d'attribut en appelant l'interface rknn_custom_op_get_op_attr() et en passant dans le champ d'attribut. L'information d'attribut est représentée par rknn_custom_op_attr. Le tampon de type vide, dtype et nombre d'éléments dans rknn_custom_op_attr représentent un segment de mémoire. Les développeurs peuvent obtenir un tableau du type numérique correspondant en cassant avec force le type de pointeur tampon en C/C++ basé sur le dtype.

###### 4.2.1.4.1.1 Fonction de rappel d'initialisation {#421411-init-callback-function}

Il est utilisé pour analyser les informations de l'opérateur ou initialiser des tampons temporaires ou des tampons entrées/sorties, par exemple pour l'attribution d'un tampon temporaire. Le code de la fonction de rappel init est le suivant:

Opérateur du processeur:

```text
/**
* cpu kernel init callback for custom op
*/
int custom_op_init_callback(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
              rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("custom_op_init_callback\n");
  // create tmp buffer
  float* tmp_buffer = (float*)malloc(inputs[0].attr.n_elems * sizeof(float));
  op_ctx->priv_data = tmp_buffer;
  return 0;
}
```

Opérateur du GPU:

```text
/**
* opencl kernel init callback for custom op
* */
int relu_init_callback_gpu(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
             rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("relu_init_callback_gpu\n");
  // 获取opencl context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // create tmp cl buffer
  cl_mem* memObject = (cl_mem*)malloc(sizeof(cl_mem) * 2);
  memObject[0] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, inputs[0].attr.size, NULL, NULL);
  memObject[1] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, outputs[0].attr.size, NULL, NULL);
  op_ctx->priv_data = memObject;
  return 0;
}
```

###### 4.2.1.4.1.2 Préparer la fonction de rappel {#421412-prepare-callback-function}

Cette fonction de callback est appelée pour chaque inférence de cadre et est actuellement réservée pour l'avenir.

###### 4.2.1.4.1.3 Fonction de rappel de calcul {#421413-compute-callback-function}

C'est la fonction de calcul d'un opérateur personnalisé. Les développeurs doivent compléter la fonction du noyau dont les entrées et sorties sont des données flow32 au format NCHW ou UNDEFINED.

1. calculez le rappel (CPU). Si le développeur veut implémenter une couche personnalisée qui exécute la fonction softmax, un exemple de la fonction de calcul de l'opérateur CPU est le suivant:

```text
/**
 * float32 kernel implemetation sample for custom op
 * */
int compute_custom_softmax_float32(rknn_custom_op_context* op_ctx,
rknn_custom_op_tensor* inputs, uint32_t n_inputs,
                                 rknn_custom_op_tensor* outputs, uint32_t
n_outputs)
{
  unsigned char* in_ptr = (unsigned char*)inputs[0].mem.virt_addr +
inputs[0].mem.offset;
  unsigned char* out_ptr = (unsigned char*)outputs[0].mem.virt_addr +
outputs[0].mem.offset;
  int axis = 0;
  const float* in_data = (const float*)in_ptr;
  float* out_data = (float*)out_ptr;
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  rknn_custom_op_attr op_attr;
  rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
  if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
    axis = ((int64_t*)op_attr.data)[0];
  }

  printf("op name = %s, axis = %d\n", name.c_str(), axis);
  float* tmp_buffer = (float*)op_ctx->priv_data;
  // kernel implemetation for custom op
  {
    int inside = 1;
    int outside = 1;
    int channel = 1;

    while (axis < 0) {
      axis += inputs[0].attr.n_dims;
    }

    for (int i = 0; i < axis; i++) {
      outside *= inputs[0].attr.dims[i];
    }
    channel = inputs[0].attr.dims[axis];
    for (int i = axis; i < inputs[0].attr.n_dims; i++) {
      inside *= inputs[0].attr.dims[i];
    }

    for (int y = 0; y < outside; y++) {
      const float* src_y = in_data + y * inside;
      float* dst_y = out_data + y * inside;
      float max_data = -FLT_MAX;
      float sum_data = 0.0f;

      for (int i = 0; i < inside; ++i) {
        max_data = fmaxf(max_data, src_y[i]);
      }
      for (int i = 0; i < inside; ++i) {
        tmp_buffer[i] = expf(src_y[i] - max_data);
        sum_data += tmp_buffer[i];
      }
      for (int i = 0; i < inside; ++i) {
        dst_y[i] = tmp_buffer[i] / sum_data;
      }
    }
  }
  return 0;
}
```

1. calculez la fonction de rappel (GPU)

Pour les opérateurs GPU, les développeurs peuvent effectuer les étapes suivantes de la fonction callback :

Le développeur récupère les objets OpenCL cl_context , cl_command_queue et cl_kernel de gpu_ctx dans rknn_custom_op_context . Ce processus exige que le développeur effectue des conversions de type de données.

Si nécessaire, l'utilisateur crée des tampons d'objet cl_mem pour les entrées ou sorties op.

Définissez les paramètres de fonction du cl_kernel .

Les données tampons d'entrée des arguments de fonction du noyau OpenCL ne prennent actuellement en charge que le flotteur; d'autres types ne sont pas encore pris en charge.

Lorsque la copie zéro est utilisée, l'appel de clImportMemoryARM peut aider l'utilisateur à cartographier la mémoire du tenseur d'entrée dans la structure OpenCL cl_mem. Le tenseur d'entrée contient déjà les données d'entrée, de sorte que l'utilisateur n'a pas besoin de les copier à nouveau. Ce processus peut également être géré dans la fonction callback init, où la structure cl_mem est enregistrée dans le membre priv_data, et enfin priv_data est lue et utilisée dans le callback de calcul.

Lancez le cl_kernel de manière à bloquer.

Les données d'entrée à l'intérieur du noyau CL sont fournies en mise en page NCHW.

Si le développeur a besoin du processeur pour accéder aux données après la fin du calcul du GPU, le cache du tenseur de sortie doit être vidé en appelant la fonction rknn_mem_sync avant de lire les données.

En supposant que le développeur veuille implémenter une couche personnalisée qui exécute la fonction relu, un exemple de la fonction de calcul de l'opérateur GPU est le suivant:

```text
/**
 * opencl kernel init callback for custom op
 * */
int compute_custom_relu_float32(rknn_custom_op_context* op_ctx,
rknn_custom_op_tensor* inputs, uint32_t num_inputs,
                              rknn_custom_op_tensor* outputs, uint32_t
num_outputs)
{
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  // get context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // get command queue
  cl_command_queue queue = (cl_command_queue)op_ctx->gpu_ctx.cl_command_queue;

  // get kernel
  cl_kernel kernel = (cl_kernel)op_ctx->gpu_ctx.cl_kernel;

  // import input/output buffer
  const cl_import_properties_arm props[3] = {
    CL_IMPORT_TYPE_ARM,
    CL_IMPORT_TYPE_DMA_BUF_ARM,
    0,
  };

  cl_int status;
  cl_mem inObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props,
&inputs[0].mem.fd,
                                    inputs[0].mem.offset + inputs[0].mem.size,
&status);
  if (status != CL_SUCCESS) {
    printf("Tensor: %s clImportMemoryARM failed\n", inputs[0].attr.name);
  }
  cl_mem outObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props,
&outputs[0].mem.fd,
                                     outputs[0].mem.offset + outputs[0].mem.size,
&status);
  if (status != CL_SUCCESS) {
    printf("Tensor: %s clImportMemoryARM failed\n", outputs[0].attr.name);
  }

  int in_type_bytes = get_type_bytes(inputs[0].attr.type);
  int out_type_bytes = get_type_bytes(outputs[0].attr.type);
  int in_offset = inputs[0].mem.offset / in_type_bytes;
  int out_offset = outputs[0].mem.offset / out_type_bytes;
  unsigned int elems = inputs[0].attr.n_elems;

  // set kernel args
  int argIndex = 0;
  clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &inObject);
  clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &outObject);
  clSetKernelArg(kernel, argIndex++, sizeof(int), &in_offset);
  clSetKernelArg(kernel, argIndex++, sizeof(int), &out_offset);
  clSetKernelArg(kernel, argIndex++, sizeof(unsigned int), &elems);
  // set global worksize
  const size_t global_work_size[3] = {elems, 1, 1};

  // enqueueNDRangeKernel
  clEnqueueNDRangeKernel(queue, kernel, 1, NULL, global_work_size, NULL, 0, NULL,
NULL);

  // finish command queue
  clFinish(queue);

  // //cpu access data after sync to device
  // rknn_mem_sync(&outputs[0].mem, RKNN_MEMORY_SYNC_FROM_DEVICE);
  // // save output npy
  // char output_path[PATH_MAX];
  // sprintf(output_path, "%s/cpu_output%d.npy", ".", 0);
  // unsigned char* out_data = (unsigned char*)outputs[0].mem.virt_addr+outputs[0].mem.offset;
  // save_npy(output_path, (float*)out_data, &inputs[0].attr);
  return 0;
}
```

###### 4.2.1.4.1.4 Détruire la fonction de rappel {#421414-destroy-callback-function}

Il est utilisé pour détruire les tampons temporaires ou les tampons d'entrée/sortie des opérateurs personnalisés. Le code d'échantillonnage pour détruire le tampon temporaire est le suivant:

Opérateur de processeur

```text
/**
* cpu kernel destroy callback for custom op
*/
int custom_op_destroy_callback(rknn_custom_op_context* op_ctx)
{
  printf("custom_op_destroy_callback\n");
  // clear tmp buffer
  free(op_ctx->priv_data);
  return 0;
}
```

Opérateur GPU

```text
/**
* opencl kernel destroy callback for custom op
*/
int relu_destroy_callback_gpu(rknn_custom_op_context* op_ctx)
{
  // clear tmp buffer
  printf("relu_destroy_callback_gpu\n");
  cl_mem* memObject = (cl_mem*)op_ctx->priv_data;
  clReleaseMemObject(memObject[0]);
  clReleaseMemObject(memObject[1]);
  free(memObject);
  return 0;
}
```

##### 4.2.1.4.2 Enregistrer l'opérateur personnalisé {#42142-register-custom-operator}

Après avoir défini la structure rknn_custom_op, vous devez appeler rknn_register_custom_ops() pour l'enregistrer dans rknn_context. Cette interface permet d'enregistrer simultanément plusieurs opérateurs personnalisés.

Après avoir complété la fonction de callback de calcul du CPU, l'exemple de code pour enregistrer un opérateur personnalisé du CPU nommé "cstSoftmax" et "ArgMax" est le suivant:

Opérateur de processeur

```text
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

Opérateur GPU

Pour les opérateurs GPU, l'enregistrement du noyau OpenCL est supporté de deux manières : chaîne constante ou chemin de fichier. Lorsque cl_source_size dans la structure rknn_custom_op est égale à 0, cl_kernel_source représente le chemin de fichier du noyau OpenCL. Lorsque cl_source_size est supérieur à 0, cl_kernel_source représente la chaîne de fonction du noyau OpenCL. Le code d'exemple du noyau OpenCL avec fonction relu enregistrée comme une chaîne est le suivant:

```text
char* cl_kernel_source = "#pragma OPENCL EXTENSION cl_arm_printf : enable"
    "#pragma OPENCL EXTENSION cl_khr_fp16 : enable "
    " __kernel void relu_float(__global const float* input, __global float* output, int "
    "in_offset, int out_offset, const unsigned int elems) "
    "{"
    " int gid = get_global_id(0);"
    " if (gid < elems) {"
    " float in_value = input[in_offset + gid];"
    " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
    " }"
    "}"
    "__kernel void relu_half(__global const half* input, __global half* output, int in_offset, "
    "int out_offset, const unsigned int elems)"
    "{"
    " int gid = get_global_id(0);"
    " if (gid < elems) {"
    " half in_value = input[in_offset + gid];"
    " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
    " }"
    "}";
```

Après avoir complété la fonction du noyau OpenCL et la fonction de callback de calcul GPU, vous pouvez configurer le tableau de structure rknn_custom_op et enregistrer l'opérateur GPU. Le code type pour l'enregistrement de l'opérateur GPU est le suivant:

```text
// GPU operators
rknn_custom_op user_op[1];
memset(user_op, 0, sizeof(rknn_custom_op));
strncpy(user_op->op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op->version = 1;
user_op->target = RKNN_TARGET_TYPE_GPU;
user_op->init = relu_init_callback_gpu;
user_op->compute = compute_custom_relu_float32;
user_op->destroy = relu_destroy_callback_gpu;
#ifdef LOAD_FROM_PATH
user_op->cl_kernel_source = "./custom_op.cl";
user_op->cl_source_size = 0;
#else
user_op->cl_kernel_source = cl_kernel_source;
user_op->cl_source_size = strlen(cl_kernel_source);
#endif
strcpy(user_op->cl_kernel_name, "relu_float");

ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

Avant d'enregistrer et d'appeler cette interface, vous devez définir clairement le op_type de l'opérateur personnalisé, préparer les informations de l'opérateur et configurer le tableau rknn_custom_op. Chaque type d'opérateur personnalisé doit appeler l'interface d'enregistrement une fois, et les opérateurs du même type sur le réseau doivent être appelés une seule fois.

##### 4.2.1.4.3 Inférence du modèle {#42143-model-inference}

Après avoir enregistré tous les opérateurs, vous pouvez utiliser l'API générale ou le processus d'API à copie zéro pour compléter l'inférence.

##### 4.2.1.4.4 Analyse de l'exactitude des dispositifs connectés {#42144-connected-device-accuracy-analysis}

La fonction de débogage connectée par carte des opérateurs personnalisés exige que la version rknn_server &gt;= 1.6.0.

Lors du débogage connecté à la carte, RKNN Server utilisera dlopen pour ouvrir la bibliothèque de plugins utilisateur personnalisée d'un répertoire spécifique afin d'obtenir des informations sur l'opérateur. Pour enregistrer des opérateurs personnalisés via l'approche de la bibliothèque plugin, l'utilisateur doit implémenter une fonction nommée get_rknn_custom_op .

Si l'utilisateur doit effectuer une analyse de précision de l'appareil connecté sur un modèle contenant des opérateurs personnalisés, les étapes spécifiques sont les suivantes:

1. Implémentez une fonction get_rknn_custom_op() et les fonctions de rappel nécessaires, et compilez-les dans une bibliothèque pour le système correspondant. Le nom de la bibliothèque de plugin compilé doit être préfixé avec "librkcst_", par exemple, le nom de la bibliothèque est librkcst_relu.so .

2. Placez le plugin dans /vendor/lib64/ (Arm64-v8a Android) ou /usr/lib/rknpu/op_plugins (Linux)

3. Utilisez l'interface Python de RKNN-Toolkit2 sur l'hôte ou l'ordinateur supérieur pour effectuer une analyse de précision de l'appareil connecté.

Le code d'échantillonnage pour la fonction get_rknn_custom_op est le suivant:

```text
std::vector<std::string> get_all_plugin_paths(std::string plugin_dir)
{
  std::vector<std::string> plugin_paths;
  if (access(plugin_dir.c_str(), 0) != 0) {
    fprintf(stderr, "Can not access plugin directory: %s, please check it!\n",
plugin_dir.c_str());
  }

  DIR* dir;
  struct dirent* ent;
  const char* prefix = RKNN_CSTOP_PLUGIN_PREFIX; // All library file names should start with this prefix

  if ((dir = opendir(plugin_dir.c_str())) != NULL) {
    while ((ent = readdir(dir)) != NULL) {
      if (ent->d_type == DT_REG) {
        const char* filename = ent->d_name;
        size_t len = strlen(filename);

        if (len > 10 && strncmp(filename, prefix, strlen(prefix)) == 0) {
         printf("Found plugin: %s file in %s\n", filename, plugin_dir.c_str());
         plugin_paths.push_back(plugin_dir + "/" + filename);
        }
      }
    }
    closedir(dir);
  } else {
    fprintf(stderr, "Unable to open directory");
  }

  return plugin_paths;
}

// the default path of the custom operator plugin libraries
std::string plugin_dir =
#if defined(__ANDROID__)
# if defined(__aarch64__)
    "/vendor/lib64/";
# else
    "/vendor/lib/";
# endif // __aarch64__
#elif defined(__linux__)
    "/usr/lib/rknpu/op_plugins/";
#endif

std::vector<std::string> plugin_paths = get_all_plugin_paths(plugin_dir);
std::vector<void*> so_handles;
for (auto path : plugin_paths) {
printf("load plugin %s\n", path.c_str());
void* plugin_lib = dlopen(path.c_str(), RTLD_NOW);
char* error = dlerror();
if (error != NULL) {
    fprintf(stderr, "dlopen %s fail: %s.\nPlease try to set 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:%s'\n",
           path.c_str(), error, plugin_dir.c_str());
    dlclose(plugin_lib);
    return -1;
}
printf("dlopen %s successfully!\n", path.c_str());
get_custom_op_func custom_op_func = (get_custom_op_func)dlsym(plugin_lib,
"get_rknn_custom_op");
error = dlerror();
if (error != NULL) {
    fprintf(stderr, "dlsym fail: %s\n", error);
    dlclose(plugin_lib);
    return -1;
}

rknn_custom_op* user_op = custom_op_func();
ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
    printf("rknn_register_custom_ops fail! ret = %d\n", ret);
    return -1;
}
so_handles.push_back(plugin_lib);
}
```

La bibliothèque plugin a les notes suivantes:

Une bibliothèque de plugins opérateur personnalisé ne peut enregistrer qu'un seul opérateur personnalisé. Si plusieurs opérateurs personnalisés doivent être enregistrés, plusieurs bibliothèques de plugins doivent être créées.

Le nom de la bibliothèque de plugins doit commencer par "librkcst_" et se terminer par .so.

Si la bibliothèque de plugins est implémentée en code C++, afin d'ouvrir correctement les symboles de fonction dans l'interface C, les macros suivantes doivent être ajoutées avant et après la définition de la fonction:

```text
#ifdef __cplusplus
extern "C" {
#endif

//code

#ifdef __cplusplus
} // extern "C"
#endif
```

Si dlopen ne charge pas la bibliothèque de plugins, vous devez vérifier si la variable d'environnement LD_LIBRARY_PATH est définie et si le répertoire contenant la bibliothèque de plugins est dans le chemin spécifié par la variable d'environnement.

{% endraw %}
