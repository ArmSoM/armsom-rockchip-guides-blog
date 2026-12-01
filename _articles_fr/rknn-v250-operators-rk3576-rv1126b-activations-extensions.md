---
title: RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions
description: RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions · Paramètres d'exploitation complets et contraintes à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions · Paramètres d'exploitation complets et contraintes à partir de la source V2.5.0.
translation_key: rknn-v250-operators-rk3576-rv1126b-activations-extensions
slug: rknn-v250-operators-rk3576-rv1126b-activations-extensions
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- NPU
- V2.5.0
- RK3576/RV1126B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cette référence de plate-forme RKNN2 V2.5.0 aide les développeurs ArmSoM à sélectionner et adapter les modèles. Il n'établit pas de support sur chaque carte ArmSoM: vérifier la carte SoC, Toolkit2, Runtime, pilote NPU et versions BSP. La source ne spécifie aucune version universelle du noyau Linux. Aucune validation matérielle ArmSoM n'a été effectuée.

Source: RKNN2 chinois et anglais, respectivement, pour les opérateurs et les contraintes. Le chinois suit l'édition chinoise; l'anglais, le russe et l'allemand suivent l'édition anglaise. Les contraintes liées à la plate-forme demeurent distinctes. Le PDF anglais contient des chiffres d'entrées-sorties et des tableaux de sortie chinois; leur provenance est conservée avec des tableaux localisés modifiables. Les orthographes sources comme ConvTranpose et les équations LSTM/GRU originales sont conservées; ces équations ne sont pas des corrections aux implémentations SDK.

Pages sources: CN 263–278; EN 271–286.

[Rockchip RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<details markdown="1">
<summary>Série de référence de l'opérateur</summary>

[RKNN2 V2.5.0 · RK3566/RK3568: Bases et convolution](/fr/articles/rknn-v250-operators-rk3566-rk3568-convolution/)

[RKNN2 V2.5.0 · RK3566/RK3568:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3566-rk3568-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3566/RK3568: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3566-rk3568-shape-indexing/)

[RKNN2 V2.5.0 · RK3566/RK3568:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3566-rk3568-activations-extensions/)

[RKNN2 V2.5.0 · RK3588: Bases et convolution](/fr/articles/rknn-v250-operators-rk3588-convolution/)

[RKNN2 V2.5.0 · RK3588:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3588-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3588: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3588-shape-indexing/)

[RKNN2 V2.5.0 · RK3588:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3588-activations-extensions/)

[RKNN2 V2.5.0 · RK3562: Bases et convolution](/fr/articles/rknn-v250-operators-rk3562-convolution/)

[RKNN2 V2.5.0 · RK3562:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3562-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3562: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3562-shape-indexing/)

[RKNN2 V2.5.0 · RK3562:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3562-activations-extensions/)

[RKNN2 V2.5.0 · RV1103/RV1106: Bases et convolution](/fr/articles/rknn-v250-operators-rv1103-rv1106-convolution/)

[RKNN2 V2.5.0 · RV1103/RV1106:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rv1103-rv1106-recurrent-pooling/)

[RKNN2 V2.5.0 · RV1103/RV1106: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103-rv1106-shape-indexing/)

[RKNN2 V2.5.0 · RV1103/RV1106:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103-rv1106-activations-extensions/)

[RKNN2 V2.5.0 · RK3576/RV1126B: Bases et convolution](/fr/articles/rknn-v250-operators-rk3576-rv1126b-convolution/)

[RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3576-rv1126b-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3576/RV1126B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3576-rv1126b-shape-indexing/)

**RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions**

[RKNN2 V2.5.0 · RK2118: Bases et convolution](/fr/articles/rknn-v250-operators-rk2118-convolution/)

[RKNN2 V2.5.0 · RK2118:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk2118-recurrent-pooling/)

[RKNN2 V2.5.0 · RK2118: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk2118-shape-indexing/)

[RKNN2 V2.5.0 · RK2118:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk2118-activations-extensions/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Bases et convolution](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-convolution/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

[RKNN2 V2.5.0 · Prise en charge et contraintes de l'opérateur CPU](/fr/articles/rknn-v250-operators-cpu/)

[RKNN2 V2.5.0 · Support et contraintes de l'opérateur GPU](/fr/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution](/fr/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## Sigmoïde {#sigmoid}

Compte tenu d'un tenseur d'entrée, la fonction y=1/(1+exp(-x)) est appliquée par élément au tenseur d'entrée pour produire le tenseur de sortie.

### Entrées {#inputs}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support}

- Multi-core : Pas encore pris en charge

## Tanh {#tanh}

Calcule la tangente hyperbolique de l'élément tenseur d'entrée donné-sise

### Entrées {#inputs-1}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-1}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-1}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-1}

- Multi-core : Pas encore pris en charge

## Plus doux {#softplus}

Applique l'élément de fonction Softplus dans le sens y=ln(exp(x)+1)

### Entrées {#inputs-2}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-2}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-2}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-2}

- Multi-core : Pas encore pris en charge

## Sigmoïde dur {#hardsigmoid}

Étant donné un tenseur d'entrée, la fonction y=max(0,min(1,alpha\*x+beta)) est appliquée par élément au tenseur d'entrée pour produire le tenseur de sortie, où alpha=1/6, beta=0,5

### Entrées {#inputs-3}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-3}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-3}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-3}

- Multi-core : Pas encore pris en charge

## Swish dur {#hardswish}

Applique l'élément de fonction HardSwish dans le sens y = x \* max(0, min(1, alpha \* x + bêta)) = x \* HardSigmoid(x), où alpha=1/6, beta=0,5

### Entrées {#inputs-4}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-4}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-4}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-4}

- Multi-core : Pas encore pris en charge

## Élu {#elu}

Étant donné un tenseur d'entrée, la fonction f(x)=alpha\*(exp(x)-1.) pour x&lt;0, f(x)=x pour x&gt;=0 est appliquée en sens de l'élément au tenseur d'entrée pour produire le tenseur de sortie, où alpha=1

### Entrées {#inputs-5}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-5}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-5}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-5}

- Multi-core : Pas encore pris en charge

## exSwish {#exswish}

Applique l'élément de fonction de l'unité linéaire Sigmoïde. La fonction Swish est aussi connue sous le nom de fonction SiLU, y=x\*sigmoid(x)

### Entrées {#inputs-6}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-6}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-6}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-6}

- Multi-core : Pas encore pris en charge

## exMish {#exmish}

Compte tenu d'un tenseur d'entrée, la fonction mish(x)=xtanh(softplus(x))=xtanh(ln(1+e^{x}) est appliquée par élément au tenseur d'entrée pour produire le tenseur de sortie.

### Entrées {#inputs-7}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-7}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-7}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-7}

- Multi-core : Pas encore pris en charge

## exGelu {#exgelu}

Étant donné qu'il s'agit d'un tenseur d'entrée, y=x\*Φ(x) est appliqué par élément pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à tân: y=0,5\*x\*(1+Tanh(sqrt(2/π)\*(x+0,044715\*x^3))

### Entrées {#inputs-8}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-8}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-8}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-8}

- Multi-core : Pas encore pris en charge

## Péché {#sin}

Calcule le péché de l'élément tenseur d'entrée donné-sise

### Entrées {#inputs-9}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-9}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-9}

- T1:float16(Teneur)

### Autres services d ' appui {#other-support-9}

- Multi-core : Pas encore pris en charge

## Parce que {#cos}

Calcule les Cos de l'élément tenseur d'entrée donné-sise

### Entrées {#inputs-10}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-10}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-10}

- T1:float16(Teneur)

### Autres services d ' appui {#other-support-10}

- Multi-core : Pas encore pris en charge

## où {#where}

Obtient des valeurs à partir de x\_tensor ou y\_tensor selon mask\_tensor. Lorsque la position de mask\_tensor est True, la valeur de x\_tensor à la position correspondante est prise; sinon, la valeur de y\_tensor est prise.

### Entrées {#inputs-11}

- masque\_tenseur:T1
    - shape:\[batch,channel,height,width\]
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator
- x\_tenseur:T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator
- _tenseur : T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator

### Produits {#outputs-11}

- sortie:T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-11}

- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)

## exConvStreaming {#exconvstreaming}

Pour réduire la latence des modèles de parole, l'entrée de la Convolution originale est divisée en plusieurs tranches de temps. Chaque tranche de temps sert à calculer la convolution, et les résultats sont mis en cache pour les périodes subséquentes, ce qui permet d'obtenir un traitement audio en streaming.

### Entrées {#inputs-12}

- input\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: currently width=1 is supported.
    - Quantization support
        - per-layer
- Poids:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### Produits {#outputs-12}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Attributs {#attributes}

- Les étapes:int(strides\_h,strides\_w)
    - stride\_h∈\[1,7\]
    - stride\_w∈\[1,7\]
- les tampons:int(pads\_top,pads\_left,pads\_bottom,pads\_right)
    - pads\_top∈\[0,15\]
    - pads\_left∈\[0,15\]
    - pads\_bottom∈\[0,15\]
    - pads\_right∈\[0,15\]
- Groupe:int
- dilatations:int(dilatations\_h, dilatations\_w)
    - dilations\_h∈\[1,32\]
    - dilations\_w∈\[1,32\]

### Type de données Contraintes {#data-type-constraints-12}

- T1:float16(Teneur)

### Autres services d ' appui {#other-support-11}

- Multi-core : Pas encore pris en charge

## exConvStreamingPRelu/LeakyRelu {#exconvstreamingpreluleakyrelu}

Calcul fusionné exConvStreaming et PRelu/LeakyRelu, sortie = PRelu(exConvStreaming(Input)) ou sortie = LeakyRelu(exConvStreaming(Input)). Les contraintes de description et de spécification sont les mêmes que exConvStreaming

## exGlu {#exglu}

Fonction de l'unité linéaire graduée, où a est la première moitié de la matrice d'entrée et b est la seconde moitié GLU(a,b)=a-

### Entrées {#inputs-13}

- Entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### Produits {#outputs-13}

- Produit:T1
    - shape:\[batch,channel/2,height,width\]
    - Quantization support:per-layer

### Type de données Contraintes {#data-type-constraints-13}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-1}

- axe: int (valeur par défaut = 1)
    - The dimension to split the input
    - Constraint: only 1 is supported

### Autres services d ' appui {#other-support-12}

- Multi-core : Pas encore pris en charge

## exMatMul {#exmatmul}

Opération de multiplication des matrices

```text
Y = A·B + C    if c_type = "add"
Y = A·B * C    if c_type = "mul"
```

### Entrées {#inputs-14}

- A:T1
    - shape:\[b,k,1,n\]
        - k ∈(0,8192\]
    - Quantization support
        - per-layer
- B:T1
    - shape:\[b,k,1,m\]
    - Quantization support
        - per-layer
- C(facultatif):T1,T2
    - shape:\[b,n,1,m\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### Produits {#outputs-14}

- Y:T1
    - shape:\[b,n,1,m\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-14}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)

### Attributs {#attributes-2}

- c\_type : chaînes (par défaut "add")
    - add and mul are optional, indicating whether C is added or multiplied

### Autres services d ' appui {#other-support-13}

- Multi-core : Non pris en charge

## exNorm {#exnorm}

Effectue diverses opérations de normalisation sur les données d'entrée. Actuellement, trois types sont pris en charge : LayerNormalization, RMSNormalization et MeanVarianceNormalization:

```text
LayerNorm(x) = ((x - μ) / sqrt(σ^2 + ε)) * W + B
```

```text
RMSNorm(x) = (x / sqrt(RMS^2 + ε)) * W + B
```

```text
MeanVarianceNorm(x) = ((x - μ) / sqrt(Variance + ε)) * W + B
```

Où: x est le vecteur d'entrée. μ et ε2 sont la moyenne et la variance du vecteur d'entrée respectivement:

```text
μ = (1/H) * Σ[i=1..H](x_i)
```

```text
σ^2 = (1/H) * Σ[i=1..H]((x_i - μ)^2)
```

RMS est le carré moyen racine du vecteur d'entrée:

```text
RMS = sqrt((1/H) * Σ[i=1..H](x_i^2))
```

La variation est la variance équivalente du vecteur d'entrée:

```text
Variance = (1/H) * Σ[i=1..H](x_i^2) - μ^2
```

ε est un petit nombre utilisé pour empêcher la division de zéro. W et B sont des paramètres optionnels.

### Entrées {#inputs-15}

- X:T1
    - shape:\[batch,channel,height,width\]
- W(facultatif):T1
    - shape:\[batch,channel,height,width\]
- B(facultatif):T1
    - shape:\[batch,channel,height,width\]

### Produits {#outputs-15}

- Y:T1
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-15}

- T1:float16(Teneur)

### Attributs {#attributes-3}

- epsilon: flotteur (valeur par défaut 1e-05)
    - The epsilon value used to prevent division by 0
- mode:chaîne
    - Three normalization modes are available: layer, rms, and mean\_var
- axes: int64\[\] (valeur par défaut \[1\])
    - Normalization axes, currently only \[1\] and \[1,2,3\] are supported

### Autres services d ' appui {#other-support-14}

- Multi-core : Pas encore pris en charge

## exSDPAttention {#exsdpattention}

Calcule l'attention à l'échelle du produit point (SDPA) entre la requête, la clé et la valeur

### Entrées {#inputs-16}

- requête :T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
    - Quantization support
        - per-layer
- clé:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- valeur:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
    - Quantization support
        - per-layer
- masque(facultatif):T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - By default, supports broadcasting along arbitrary dimensions
        - After FA support is enabled, only three specifications are supported: \[b,c,1,1\], \[1,c,1,1\], and \[1,c,h,w\]
- Échelle(facultative):T3

### Produits {#outputs-16}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-16}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

### Autres services d ' appui {#other-support-15}

- Multi-core: RK3576 supporté / RV1126B non supporté
- FlashAttentionV2 (FA) : pris en charge
    - Implemented based on https://arxiv.org/abs/2307.08691. Acceleration is achieved by caching inner loops and reducing bandwidth usage, but this increases the model size. Please choose whether to enable it according to your specific scenario and model
    - RKNPU driver version &gt;= 0.9.7
    - RKNPU Runtime library (librknnrt.so) version &gt;= 2.1.0
    - Supported data type: float16

## exWindow {#exwindow}

exWindow provient des opérations window\_partition et window\_revers de swin\_transformer. Dans le papier original, les fonctions d'entrée sont divisées en plusieurs fenêtres non-overlaping, chacune de la taille window\_size × window\_size. Les caractéristiques d'entrée et de sortie doivent être des formes à 4 dimensions, séparées dans les directions de hauteur et de largeur. La mise en œuvre du système pytorch est la suivante :

```python
def window_partition(x, window_size):
    """
    Args:
        x: (B, C, H, W)
        window_size (int): window size
    Returns:
        windows: (B, C, num_windows * num_windows, window_size * window_size)
    """
    B, C, H, W = x.shape
    x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
    windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size * window_size)
    return windows

def window_reverse(windows, window_size, H, W):
    """
    Args:
        windows: (B, C, num_windows * num_windows, window_size * window_size)
        window_size (int): Window size
        H (int): Height of image
        W (int): Width of image
    Returns:
        x: (B, C, H, W)
    """
    B, C, _, _ = windows.shape
    x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
    x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
    return x
```

### Entrées {#inputs-17}

- X:T1
    - shape:\[batch,channel,height,width\]

### Produits {#outputs-17}

- Y:T1
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-17}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-4}

- mode:chaîne
    - Supported modes: partition, reverse, partition\_num\_first
        - partition: implemented with reference to window\_partition;
        - reverse: implemented with reference to window\_reverse;
        - partition\_num\_first: the difference from partition is that the H,W of partition\_num\_first are divided according to num\_windows, while the H,W of partition are divided according to window\_sizes.
- window\_sizes:listofints
    - A 2-dimensional vector, the window size. Defines the height and width of each window. Attention computation and feature extraction within the window are based on this size.
- num\_windows:listofints
    - A 2-dimensional vector, the number of windows. Defines how many windows the height and width of the input feature are divided into.

### Autres services d ' appui {#other-support-16}

- Multi-core : Pas encore pris en charge
{% endraw %}
