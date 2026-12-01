---
title: 'RKNN2 V2.5.0 · RK3576/RV1126B: Formes, slices et transposes'
description: RKNN2 V2.5.0 · RK3576/RV1126B:Shapes, sliceing and transposing · Paramètres et contraintes d'opérateur complets à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Shapes, sliceing and transposing · Paramètres et contraintes d'opérateur complets à partir de la source V2.5.0.
translation_key: rknn-v250-operators-rk3576-rv1126b-shape-indexing
slug: rknn-v250-operators-rk3576-rv1126b-shape-indexing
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

Pages sources: CN 250–263; EN 258–271.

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

**RKNN2 V2.5.0 · RK3576/RV1126B: Formes, slices et transpos**

[RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3576-rv1126b-activations-extensions/)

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

## Relu {#relu}

Définit les valeurs négatives du tenseur d'entrée à zéro, en maintenant les valeurs positives inchangées

### Entrées {#inputs}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### Produits {#outputs}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support}

- Multi-core : Pas encore pris en charge

## Clip/ReLU6 {#cliprelu6}

Copie les valeurs du tenseur d'entrée vers la plage \[0,6\]

### Entrées {#inputs-1}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### Produits {#outputs-1}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-1}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-1}

- Multi-core : Pas encore pris en charge

## PRelu {#prelu}

Échelle les valeurs négatives du tenseur d'entrée par un paramètre apprenant, en maintenant des valeurs positives inchangées

### Entrées {#inputs-2}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel
    - Broadcasting support
        - None

### Produits {#outputs-2}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### Attributs {#attributes}

- pente: coefficient de PRelu
    - Only a single scalar or C-dimension coefficients are supported

### Type de données Contraintes {#data-type-constraints-2}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-2}

- Multi-core : Pas encore pris en charge

## Fuite {#leakyrelu}

Échelle les valeurs négatives du tenseur d'entrée par un rapport fixe, en maintenant les valeurs positives inchangées

### Entrées {#inputs-3}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### Produits {#outputs-3}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-3}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-3}

- Multi-core : Pas encore pris en charge

## Remodeler {#reshape}

Renvoie un tenseur avec la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.

### Entrées {#inputs-4}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-4}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-4}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-1}

- forme:int
    - Specifies the shape of the output tensor

### Autres services d ' appui {#other-support-4}

- Multi-core : Pas encore pris en charge

## Redimensionner {#resize}

Redimensionne le tenseur d'entrée. En général, il calcule chaque valeur dans le tenseur de sortie comme une moyenne pondérée des valeurs de tenseur d'entrée dans le voisinage (c.-à-d., les emplacements d'échantillonnage) de la position correspondante

### Entrées {#inputs-5}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- (facultatif):T2
    - Currently not supported
- échelles (facultative):T2
    - The array of scale factors along each dimension
- tailles(facultatif):T3
    - The target size of the output tensor

### Produits {#outputs-5}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-5}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int64(Teneur)

### Attributs {#attributes-2}

- antialias: int (valeur par défaut 0)
    - Currently not supported to set
- les axes:int\[\]
    - Currently not supported to set
- coordin\_transformation\_mode: chaînes (valeur par défaut "mi-\_pixel")
    - Currently only half\_pixel, pytorch\_half\_pixel, and align\_corners are supported
- cubic\_coeff\_a: flotteur (par défaut -0,75)
    - Currently not supported to set
- exclusion\_hors-tout: int (valeur par défaut 0)
    - Currently not supported to set
- extrapolation\_value: flotteur (par défaut 0)
    - Currently not supported to set
- keep\_aspect\_ratio\_policy: chaînes (valeur par défaut "stret")
    - Currently not supported to set
- mode: chaînes (valeur par défaut "nearest")
    - Currently only nearest and linear are configurable
- mode\__ le plus proche: chaînes (valeur par défaut "round\_prefer\_floor")
    - Currently not supported to set Support Note Currently only integer scaling in width/height direction is supported, and the scale factor must be an integer multiple of 2-8. If the input is (1,c,1,1), it can be scaled up to (1,c,h,w)
- Multi-core : Non pris en charge

## Tranche {#slice}

Obtient une tranche du vecteur actuel, avec les mêmes règles que le slice numpy

### Entrées {#inputs-6}

- input\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-6}

- sortie :T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-6}

- T:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-3}

- commence:int(Teneur)
    - The start position of the split: No limitation
- fin:int(Teneur)
    - The end position of the split: No limitation
- axes:int(Teneur)
    - The axis to split: any axis 0~3 is supported, and multiple axes can be selected simultaneously
- étapes:int(Teneur)
    - The step size of the corresponding axis for splitting
    - When height\*width==1&amp;&amp;channel%subc==0&amp;&amp;starts\[1\]%subc==0&amp;&amp;ends\[1\]% when subc==0&amp;&amp;steps\[1\]&lt;=subc, steps can be other than 1; otherwise, Slice OP can only run on the NPU when steps==\[1,1,1,1\]

## Souplemax {#softmax}

Cet opérateur calcule la valeur exponentielle normalisée de l'entrée donnée:

Softmax(entrée, axe) = exp(entrée − max(entrée, axe)) / --axe exp(entrée − max(entrée, axe))

L'attribut « axe » indique la dimension à laquelle Softmax est exécuté. Le tenseur de sortie a la même forme et contient les valeurs Softmax de l'entrée correspondante.

### Entrées {#inputs-7}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints

### Produits {#outputs-7}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-7}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-4}

- axe:int64
    - The axis for softmax: 1,3, i.e., channel and width directions

### Autres services d ' appui {#other-support-5}

- Multi-core : Pas encore pris en charge

## exSoftmax13 {#exsoftmax13}

Cet opérateur calcule la valeur exponentielle normalisée de l'entrée donnée:

exSoftmax13(entrée, axe) = exp(entrée − max(entrée, axe)) / --axe exp(entrée − max(entrée, axe))

L'attribut « axe » indique la dimension à laquelle Softmax est exécuté. Le tenseur de sortie a la même forme et contient les valeurs Softmax de l'entrée correspondante.

### Entrées {#inputs-8}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints

### Produits {#outputs-8}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-8}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-5}

- axe:int64
    - The axis for softmax: 1,3, i.e., channel and width directions

### Autres services d ' appui {#other-support-6}

- Multi-core : Pas encore pris en charge

## exSoftmaxMask {#exsoftmaxmask}

Cet opérateur calcule la valeur exponentielle normalisée de l'entrée donnée:

```text
input(x, mask_t, mask_value) =
    x + (mask_t - 1) * inf       if mask_value = 0
    x + mask_t * (-inf)          elif mask_value = 1
```

```text
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis(exp(input - max(input, axis)))
```

L'attribut « axe » indique la dimension à laquelle Softmax est exécuté. Le tenseur de sortie a la même forme et contient les valeurs Softmax de l'entrée correspondante.

### Entrées {#inputs-9}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints
- masque(facultatif):T1
    - shape:\[1,channel,height,width\]
        - channel∈(0,8192\]
        - width: · axis=1,No limitation; · axis=3/-1,width∈(0,8192\]

### Produits {#outputs-9}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-9}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-6}

- axe:int64
    - The axis for softmax: 1,3, i.e., channel and width directions
- valeur du masque\__int64
    - The values to be masked: 0,1

### Autres services d ' appui {#other-support-7}

- Multi-core : Pas encore pris en charge

## Séparer {#split}

Sépare le vecteur en vecteurs num\_outputs le long de la direction de l'axe. split spécifie la taille de chaque vecteur fractionné le long de l'axe

### Entrées {#inputs-10}

- input\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-10}

- sortie :T
    - One or more output vectors, determined by the num\_outputs attribute
    - shape: determined by the splitting situation
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-10}

- T:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-7}

- axe:int
    - axis∈{0,1,2,3}
- _sorties:int
- Fendue:int(Teneur)

## Sous-programme {#sub}

- Effectue la soustraction binaire par élément (C=A-B), supportant la radiodiffusion multidirectionnelle de style NumPy

### Entrées {#inputs-11}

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

### Produits {#outputs-11}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-11}

- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)

### Autres services d ' appui {#other-support-8}

- Multi-core : Non pris en charge

## Tuile {#tile}

Construit un tenseur en dormant un tenseur donné. C'est la même chose que la fonction de tuile dans Numpy, mais sans radiodiffusion

### Entrées {#inputs-12}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- répéter:T2
    - shape:\[batch,channel,height,width\]

### Produits {#outputs-12}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-12}

- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)

### Autres services d ' appui {#other-support-9}

- Multi-core : Non pris en charge

## Transpose {#transpose}

Transpose le tenseur d'entrée

### Entrées {#inputs-13}

- X:T1
    - shape:\[n1,c1,h1,w1\]
        - See Attributes for detailed constraint rules
    - Quantization support
        - per-layer

### Produits {#outputs-13}

- Y:T1,T2
    - shape:\[n2,c2,h2,w2\]
        - See Attributes for detailed constraint rules
    - Quantization support
        - per-layer

### Attributs {#attributes-8}

- L'ordre de l'axe de la perm transpose: Les restrictions des paramètres de perm sont les suivantes: (où p=268435456, q=65536)
    - perm=\[0,1,2,3\]
        - No limitation
    - perm=\[0,1,3,2\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q
    - perm=\[0,2,3,1\]
        - T1:c1&lt;8192,h1w1%8=0,w1c1&lt;p\*16
        - T2:c1&lt;8192,h1w1%8=0,w1c1&lt;p\*8
    - perm=\[0,2,1,3\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q,c1\*w1&lt;p
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q,c1\*w1&lt;p
    - perm=\[0,3,1,2\]
        - T1,T2:h1w1&lt;p,w1&lt;8192,h1c1&lt;p
    - perm=\[0,3,2,1\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q,c1&lt;p\*16
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q,c1&lt;p\*8
    - perm=\[1,0,2,3\]
        - T1:h1w1&lt;16p,n1&lt;8192,h1\*w1&lt;p
        - T2:h1w1&lt;8p,n1&lt;8192,h1\*w1&lt;p
    - perm=\[1,0,3,2\]
        - T1:h1%16=0,c1h1w1&lt;16p,h1w1&lt;2\*q
        - T2:h1%8=0,c1h1w1&lt;8p,h1w1&lt;2\*q
    - perm=\[1,2,0,3\]
        - T1:n1w1&lt;p16,c1h1w1&lt;p,w1%16=0
        - T2:n1w1&lt;p8,c1h1w1p,w1%8=0
    - perm=\[1,2,3,0\]
        - T1:h1w1&lt;p,n1&lt;p16,c1h1w1&lt;p16,n1w1&lt;p\*16
        - T2:h1w1&lt;p,n1&lt;p8,c1h1w1&lt;p8,n1w1&lt;p\*8
    - perm=\[1,3,0,2\]
        - T1:c1w1&lt;8192,n1h1&lt;p,w1%16=0
        - T2:c1w1&lt;8192,n1h1&lt;p,w1%8=0
    - perm=\[1,3,2,0\]
        - T1:c1h1w1&lt;p,n1\*h1&lt;p,w1&lt;8192,w1%16=0
        - T2:c1h1w1&lt;p,n1\*h1&lt;p,w1&lt;8192,w1%8=0
    - perm=\[2,1,0,3\]
        - T1,T2:c1&lt;8192,c1h1w1&lt;p,n1\*w1&lt;p
    - perm=\[2,1,3,0\]
        - T1:c1h1w1&lt;p,n1w1&lt;p16,c1&lt;8192,n1\*w1%4=0
        - T2:c1h1w1&lt;p,n1w1&lt;p8,c1&lt;8192,n1\*w1%4=0
    - perm=\[2,0,3,1\]
        - T1,T2:c1&lt;8192,c1h1w1&lt;p
    - perm=\[2,0,1,3\]
        - T1:n1c1h1w1&lt;p,h1w1%16=0
        - T2:n1c1h1w1&lt;p,h1w1%8=0
    - perm=\[2,3,1,0\]
        - T1:c1h1w1&lt;p,n1c1&lt;p,h1w1&lt;8192,h1\*w1%16=0
        - T2:c1h1w1&lt;p,n1c1&lt;p,h1w1&lt;8192,h1\*w1%8=0
    - perm=\[2,3,0,1\]
        - T1,T2:h1w1&lt;8192,n1c1&lt;p
    - perm=\[3,0,2,1\]
        - T1:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1\*w1%16=0
        - T2:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1\*w1%8=0
    - perm=\[3,0,1,2\]
        - T1:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1h1w1%16=0
        - T2:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1h1w1%8=0
    - perm=\[3,2,0,1\]
        - T1,T2:h1w1&lt;p,n1c1&lt;8192,n1c1w1&lt;p
    - perm=\[3,2,1,0\]
        - T1:c1h1w1&lt;p,h1w1&lt;8192,2h1w1&lt;q,n1c1&lt;p\*16,h1%16=0
        - T2:c1h1w1&lt;p,h1w1&lt;8192,2h1w1&lt;q,n1c1&lt;p\*8,h1%8=0
    - perm=\[3,1,0,2\]
        - T1,T2:h1w1&lt;p,c1w1&lt;8192,n1\*h1&lt;p
    - perm=\[3,1,2,0\]
        - T1,T2:h1w1&lt;p,n1c1&lt;8192,n1h1&lt;p,n1c1\*w1&lt;p

### Type de données Contraintes {#data-type-constraints-13}

- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-10}

- Multi-core : Pas encore pris en charge
{% endraw %}
