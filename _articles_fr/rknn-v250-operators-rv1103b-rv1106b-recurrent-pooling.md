---
title: RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux courants, arithmétiques et mise en commun
description: RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux courants, arithmétiques et mise en commun · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux courants, arithmétiques et mise en commun · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
translation_key: rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling
slug: rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling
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
- RV1103B/RV1106B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cette référence de plate-forme RKNN2 V2.5.0 aide les développeurs ArmSoM à sélectionner et adapter les modèles. Il n'établit pas de support sur chaque carte ArmSoM: vérifier la carte SoC, Toolkit2, Runtime, pilote NPU et versions BSP. La source ne spécifie aucune version universelle du noyau Linux. Aucune validation matérielle ArmSoM n'a été effectuée.

Source: RKNN2 chinois et anglais, respectivement, pour les opérateurs et les contraintes. Le chinois suit l'édition chinoise; l'anglais, le russe et l'allemand suivent l'édition anglaise. Les contraintes liées à la plate-forme demeurent distinctes. Le PDF anglais contient des chiffres d'entrées-sorties et des tableaux de sortie chinois; leur provenance est conservée avec des tableaux localisés modifiables. Les orthographes sources comme ConvTranpose et les équations LSTM/GRU originales sont conservées; ces équations ne sont pas des corrections aux implémentations SDK.

Pages sources: CN 324-331; EN 334-341.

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

[RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3576-rv1126b-activations-extensions/)

[RKNN2 V2.5.0 · RK2118: Bases et convolution](/fr/articles/rknn-v250-operators-rk2118-convolution/)

[RKNN2 V2.5.0 · RK2118:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk2118-recurrent-pooling/)

[RKNN2 V2.5.0 · RK2118: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk2118-shape-indexing/)

[RKNN2 V2.5.0 · RK2118:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk2118-activations-extensions/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Bases et convolution](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-convolution/)

**RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux courants, arithmétiques et mise en commun**

[RKNN2 V2.5.0 · RV1103B/RV1106B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

[RKNN2 V2.5.0 · Prise en charge et contraintes de l'opérateur CPU](/fr/articles/rknn-v250-operators-cpu/)

[RKNN2 V2.5.0 · Support et contraintes de l'opérateur GPU](/fr/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution](/fr/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## Div {#div}

Effectue la division binaire par élément (C=A/B), supportant la radiodiffusion multidirectionnelle de style NumPy

### Entrées {#inputs}

- A:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - \[b,c,1,1\]
        - \[scalar\]
- B:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - \[b,c,1,1\]
        - \[scalar\]

### Produits {#outputs}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints}

- T1:float16(Teneur)
- T2: flocons(constTensor)

## Élargir {#expand}

Diffusion de la tenseur d'entrée selon la forme et les règles de radiodiffusion données. La règle de radiodiffusion est similaire à numpy.array(input) \* numpy.ones(shape): les dimensions sont alignées à droite; deux dimensions correspondantes doivent avoir la même valeur, ou l'une d'elles est égale à 1

### Entrées {#inputs-1}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- forme:T2
    - shape:\[batch,channel,height,width\]

### Produits {#outputs-1}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-1}

- T1:int8(Teneur)
- T2:int64(Teneur)

Contraintes en matière de radiodiffusion

- \[b,c,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,1,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,c,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,1,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,c,1,1\]-&gt;\[b,c,h,w\],h∈\[1,8192\],w ∈\[1,8192\]

## Max. {#max}

Calcule la valeur maximale par élément du tenseur d'entrée

### Entrées {#inputs-2}

- A:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator
- B:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### Produits {#outputs-2}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### Type de données Contraintes {#data-type-constraints-2}

- T1:int8(Teneur)

### Autres services d ' appui {#other-support}

- Multi-core : Pas encore pris en charge

## Mousse {#mul}

Effectue la multiplication binaire par élément (C=A\*B), supportant la diffusion multidirectionnelle de style NumPy

### Entrées {#inputs-3}

- A:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator
- B:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### Produits {#outputs-3}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-3}

- T1:int8(Teneur)
- T2: flocons(constTensor)

## MulRelu {#mulrelu}

Calcul fondu Mul et Relu, C=Relu(A\*B)

### Entrées {#inputs-4}

- Comme Mul

### Produits {#outputs-4}

- Comme Mul

### Autres services d ' appui {#other-support-1}

- Multi-core: pris en charge

## Pad {#pad}

Étant donné un tenseur (données) contenant les données à ajouter, un tenseur (pads) contenant les valeurs de début et de fin de rembourrage pour chaque axe, un mode (mode) et une valeur constante (valeur constante), générer un tenseur (sortie) ajouté

### Entrées {#inputs-5}

- données:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- les coussinets:T2
    - shape : \[batch\_begin, channel\_begin, height\_begin, width\_begin, batch\_end, channel\_end,height\_end,width\_end\]
- valeur constante\_(facultative):T3
    - shape:\[1\]
    - Quantization support
        - per-layer

### Produits {#outputs-5}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-4}

- T1:int8(Teneur)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)

### Attributs {#attributes}

- mode : chaîne (constante de valeur par défaut)
    - Supported modes: constant, reflect
        - constantNo limitation
        - reflectchannel∈(0,8192\],height∈(0,8192\],width∈(0,8176\]

### Autres services d ' appui {#other-support-2}

- Multi-core : Pas encore pris en charge

## MaxPool {#maxpool}

MaxPool consomme un tenseur X d'entrée et applique le tenseur max en fonction de la taille du noyau, de la taille des brins et de la longueur du rembourrage. Le regroupement maximal consiste à calculer le maximum sur toutes les valeurs d'un sous-ensemble de tenseur d'entrée en fonction de la taille du noyau, et à réduire l'échantillonnage des données en tensor Y de sortie pour un traitement ultérieur. Le calcul de la forme spatiale de sortie diffère selon que le rembourrage explicite (lorsqu'on utilise des rembourrages) ou automatique (lorsqu'on utilise auto\_pad) est utilisé. Seul un rembourrage explicite est utilisé

### Entrées {#inputs-6}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,7\]
        - width∈(0,7\]

### Produits {#outputs-6}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-1}

- kernel\_shape:int64(kernel\_h,kernel\_w)
    - kernel\_h∈(0,7\]
    - kernel\_w∈(0,7\]
- auto\_pad:string
    - Padding mode: only NOTSET is supported
- Ceil\_mode:int64
    - Whether to use ceil or floor to compute the output shape: not supported
- Les étapes:int64(strides\_h,strides\_w)
    - strides\_h∈(0,8\]
    - strides\_w∈(0,8\]
- count\_include\_pad:int64\[\]
    - count\_include\_pad, whether to include pad values in computation: 1
- (pad):int64(pad\_top,pad\_left,pad\_bottom,pad\_right)
    - pad\_top∈\[0,7\]
    - pad\_left∈\[0,7\]
    - pad\_bottom∈\[0,7\]
    - pad\_right∈\[0,7\]

### Type de données Contraintes {#data-type-constraints-5}

- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## GlobalMaxPool {#globalmaxpool}

GlobalMaxPool consomme un tenseur d'entrée X et applique le cumul max sur les valeurs dans le même canal. Ceci est équivalent à un MaxPool avec noyau\_forme égale aux dimensions spatiales de l'entrée.

### Entrées {#inputs-7}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,7\]
        - width∈(0,7\]

### Produits {#outputs-7}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-2}

- kernel\_shape:int64(kernel\_h,kernel\_w)
    - kernel\_h∈(0,7\]
    - kernel\_w∈(0,7\]
- auto\_pad:string
    - Padding mode: only NOTSET is supported
- Ceil\_mode:int64
    - Whether to use ceil or floor to compute the output shape: not supported
- Les étapes:int64(strides\_h,strides\_w)
    - strides\_h∈(0,8\]
    - strides\_w∈(0,8\]
- count\_include\_pad:int64\[\]
    - count\_include\_pad, whether to include pad values in computation: 1
- (pad):int64(pad\_top,pad\_left,pad\_bottom,pad\_right)
    - pad\_top∈\[0,7\]
    - pad\_left∈\[0,7\]
    - pad\_bottom∈\[0,7\]
    - pad\_right∈\[0,7\]

### Type de données Contraintes {#data-type-constraints-6}

- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## Pois moyen {#averagepool}

- Non supporté (converti à la mise en œuvre de la convolution du côté des outils)

## GlobalA moyennePool {#globalaveragepool}

- Non supporté (converti à la mise en œuvre de la convolution du côté des outils)
{% endraw %}
