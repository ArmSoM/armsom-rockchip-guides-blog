---
title: RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux courants, arithmétiques et mise en commun
description: RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux courants, arithmétiques et mise en commun · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux courants, arithmétiques et mise en commun · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
translation_key: rknn-v250-operators-rk3576-rv1126b-recurrent-pooling
slug: rknn-v250-operators-rk3576-rv1126b-recurrent-pooling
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

Pages sources: CN 230–250; EN 237–258.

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

**RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux courants, arithmétiques et mise en commun**

[RKNN2 V2.5.0 · RK3576/RV1126B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3576-rv1126b-shape-indexing/)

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

## Div {#div}

Effectue la division binaire par élément (C=A/B), supportant la radiodiffusion multidirectionnelle de style NumPy

### Entrées {#inputs}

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

### Produits {#outputs}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints}

- T1:float16(Teneur)
- T2: flocons(constTensor)

### Autres services d ' appui {#other-support}

- Multi-core : Non pris en charge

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

- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)

Contraintes en matière de radiodiffusion

- \[b,c,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,1,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,c,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,1,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,c,1,1\]-&gt;\[b,c,h,w\],h∈\[1,8192\],w ∈\[1,8192\]

### Autres services d ' appui {#other-support-1}

- Multi-core : Non pris en charge

## GRU {#gru}

Unité de courant à glissière (GRU). Les extensions et variantes GRU sont nommées opérateurs exGRU. Les paramètres marqués (externes) sont des paramètres exclusifs à exGRU. Les formules de calcul sont les suivantes : 

```text
Equations(Default:f=Sigmoid,g=Tanh):
r_t = f(x_t · W_r + h_{t−1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t−1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t−1}) · R_h + Rb_h + Wb_h), (WRB=0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t−1} · R_h + Rb_h)) + Wb_h, (WRB=1)
H_t = (1 − z_t) ⊙ h_t + z_t ⊙ h_{t−1}
```

### Entrées {#inputs-2}

- X:T1
    - shape:\[seq\_length,batch\_size,input\_size\]
        - seqlength∈(0,8192\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - inputsize∈(0,8192\]
    - Quantization support
        - per-layer
- W:T1
    - shape:\[num\_directions,4\*hidden\_size,input\_size\]
        - inputsize∈(0,8192\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- R:T1
    - shape:\[num\_directions,4\*hidden\_size,hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- B:T2
    - shape:\[num\_directions,8\*hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- séquence\_lens:T3(facultatif)
    - shape:\[batch\_size\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
- initiale\_h:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### Produits {#outputs-2}

- Y:T1
    - shape:\[seq\_length,num\_directions,batch\_size,hidden\_size\]
        - seqlength∈(0,8192\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_h:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### Attributs {#attributes}

- linéaire\_avant\_reset:int
    - The selection of the LBR variant: 1(T) or 0(F)
- direction(externe):chaîne
    - Specifies the computation direction of the GRU
    - forward: specifies the computation direction of the GRU as forward
    - reverse: specifies the computation direction of the GRU as reverse
    - bidirectional: specifies the computation direction of the GRU as bidirectional
- séquency\_size(extern):int
    - The seqsize of the GRU input, no limitation, 4-alignment recommended
- cached\_size(extern):int
    - The hiddensize in the GRU cell, no limitation, 8-alignment recommended
- input\_layout(extern):int
    - Specifies the layout consistent with the meaning of the corresponding input shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size。
    - snc: specifies the input shape corresponding to the layout as \[seqs,batches,input\_size\]
    - (sn)c: specifies the input shape corresponding to the layout as \[seqs\*batches,input\_size,1,1\]
- sortie\_layout(extern):int
    - Specifies the layout consistent with the meaning of the corresponding output shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size、directions。
    - sbnc: specifies the output shape corresponding to the layout as \[seqs,directions,batches,hidden\_size\]
    - (sn)c: specifies the output shape corresponding to the layout as \[seqsbatches,directionsinput\_size,1,1\]

### Type de données Contraintes {#data-type-constraints-2}

- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

### Autres services d ' appui {#other-support-2}

- Multi-core : Pas encore pris en charge

## Rassemblement {#gather}

Recueille les entrées de la dimension d'axe spécifiée de l'entrée X selon les indices, et les concaténe ensemble.

### Entrées {#inputs-3}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- Indices:T2
    - The indices of the elements to gather, rank = 1

### Produits {#outputs-3}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-3}

- T1:int8(Tensor), flocons16(Tensor)
- T2:int(Teneur)

### Attributs {#attributes-1}

- axe:int(Teneur)
    - axis∈{0,1,2,3}
    - Specifies the dimension from which Indices obtains the input

### Autres services d ' appui {#other-support-3}

- Multi-core : Pas encore pris en charge

## Fûtmax {#hardmax}

Ce OP calcule la fonction d'activation hardmax de l'entrée donnée, implémentée en référence à Hardmax-13 dans onnx

```text
Hardmax(input, axis) = 1 if i = argmax(input, axis); 0 otherwise
```

### Entrées {#inputs-4}

- entrée:T
    - shape:\[batch,channel,height,width\]
        - When axis=1, height∗width∈\[1,16384);
        - When axis=3/-1, channel∗height∈\[1,16384), and subject to the transpose specification constraints

### Produits {#outputs-4}

- sortie :T
    - shape:\[batch,channel,height,width\]

### Type de données Contraintes {#data-type-constraints-4}

- T:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-2}

- axe:int
    - The axis for hardmax: axis∈{−1,1,3}, i.e., channel and width directions

## LSTM {#lstm}

Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées opérateurs exLSTM. Les paramètres marqués (externes) sont des paramètres exclusifs à exLSTM. Les formules de calcul sont les suivantes : 

```text
Equations(Default:f=Sigmoid,g=Tanh,h=Tanh):
i_t = f(x_t · W_i + h_{t−1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t−1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t−1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t−1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C_{t−1} + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```

### Entrées {#inputs-5}

- X:T1
    - shape:\[seq\_length,batch\_size,input\_size\]
        - seqlength∈(0,8192\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - inputsize∈(0,8192\]
    - Quantization support
        - per-layer
- W:T1
    - shape:\[num\_directions,4\*hidden\_size,input\_size\]
        - inputsize∈(0,8192\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- R:T1
    - shape:\[num\_directions,4\*hidden\_size,hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- B:T2,T3
    - shape:\[num\_directions,8\*hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- séquence\_lens:T4,T5(facultatif)
    - shape:\[batch\_size\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
- initiale\_h:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- initiale\_c:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### Produits {#outputs-5}

- Y:T1
    - shape:\[seq\_length,num\_directions,batch\_size,hidden\_size\]
        - seqlength∈(0,8192\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_h:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_c:T1(facultatif)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### Attributs {#attributes-3}

- direction(externe):chaîne
    - Specifies the computation direction of the LSTM
    - forward: specifies the computation direction of the LSTM as forward
    - reverse: specifies the computation direction of the LSTM as reverse
    - bidirectional: specifies the computation direction of the LSTM as bidirectional
- séquency\_size(extern):int
    - The seqsize of the LSTM input, no limitation, 4-alignment recommended
- cached\_size(extern):int
    - The hiddensize in the LSTM cell, no limitation, 8-alignment recommended
- proj\_size(extern):int
    - The proj\_size for projection, projsize∈\[0,hiddensize\]
    - Currently limited to 0, i.e. projection is not yet supported
- input\_forget(extern):int
    - cifgvariant selection: 1(T) or 0(F), currently limited to 0, i.e. not yet supported
- a\_projection(externe):int
    - projection variant: 1(T) or 0(F), currently limited to 0, i.e. not yet supported
- input\_layout(extern):int
    - Specifies the layout consistent with the meaning of the corresponding input shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size。
    - snc: specifies the input shape corresponding to the layout as \[seqs,batches,input\_size\]
    - (sn)c: specifies the input shape corresponding to the layout as \[seqs\*batches,input\_size,1,1\]
- sortie\_layout(extern):int
    - Specifies the layout consistent with the meaning of the corresponding output shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size、directions。
    - sbnc: specifies the output shape corresponding to the layout as \[seqs,directions,batches,hidden\_size\]
    - (sn)c: specifies the output shape corresponding to the layout as \[seqsbatches,directionsinput\_size,1,1\]

### Type de données Contraintes {#data-type-constraints-5}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int32(Teneur)
- T4: flocons (Écaliers)
- T5:int(Écalier)

### Autres services d ' appui {#other-support-4}

- Multi-core : Pas encore pris en charge

## Max. {#max}

Calcule la valeur maximale par élément du tenseur d'entrée

### Entrées {#inputs-6}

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

### Produits {#outputs-6}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### Type de données Contraintes {#data-type-constraints-6}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-5}

- Multi-core : Pas encore pris en charge

## Plus grande {#greater}

Calcule le résultat plus grand des tenseurs d'entrée A et B

### Entrées {#inputs-7}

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

### Produits {#outputs-7}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### Type de données Contraintes {#data-type-constraints-7}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-6}

- Multi-core : Pas encore pris en charge

## Min. {#min}

Calcule la valeur minimale par élément du tenseur d'entrée

### Entrées {#inputs-8}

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

### Produits {#outputs-8}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### Type de données Contraintes {#data-type-constraints-8}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-7}

- Multi-core : Pas encore pris en charge

## Mousse {#mul}

Effectue la multiplication binaire par élément (C=A\*B), supportant la diffusion multidirectionnelle de style NumPy

### Entrées {#inputs-9}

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

### Produits {#outputs-9}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-9}

- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)

### Autres services d ' appui {#other-support-8}

- Multi-core: RK3576 supporté / RV1126B non supporté

## MulRelu {#mulrelu}

Calcul fondu Mul et Relu, C=Relu(A\*B)

### Entrées {#inputs-10}

- Comme Mul

### Produits {#outputs-10}

- Comme Mul

### Autres services d ' appui {#other-support-9}

- Multi-core: RK3576 supporté / RV1126B non supporté

## Pad {#pad}

Étant donné un tenseur (données) contenant les données à ajouter, un tenseur (pads) contenant les valeurs de début et de fin de rembourrage pour chaque axe, un mode (mode) et une valeur constante (valeur constante), générer un tenseur (sortie) ajouté

### Entrées {#inputs-11}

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

### Produits {#outputs-11}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-10}

- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)

### Attributs {#attributes-4}

- mode : chaîne (constante de valeur par défaut)
    - Supported modes: constant, reflect
        - constantNo limitation
        - reflectchannel∈(0,8192\],height∈(0,8192\],width∈(0,8176\]

### Autres services d ' appui {#other-support-10}

- Multi-core : Pas encore pris en charge

## MaxPool {#maxpool}

MaxPool consomme un tenseur X d'entrée et applique le tenseur max en fonction de la taille du noyau, de la taille des brins et de la longueur du rembourrage. Le regroupement maximal consiste à calculer le maximum sur toutes les valeurs d'un sous-ensemble de tenseur d'entrée en fonction de la taille du noyau, et à réduire l'échantillonnage des données en tensor Y de sortie pour un traitement ultérieur. Le calcul de la forme spatiale de sortie diffère selon que le rembourrage explicite (lorsqu'on utilise des rembourrages) ou automatique (lorsqu'on utilise auto\_pad) est utilisé. Seul un rembourrage explicite est utilisé

### Entrées {#inputs-12}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### Produits {#outputs-12}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-5}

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
- stockage\_commande:int64\[\]
    - The preferred storage mode: 0

### Type de données Contraintes {#data-type-constraints-11}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## GlobalMaxPool {#globalmaxpool}

GlobalMaxPool consomme un tenseur d'entrée X et applique le cumul max sur les valeurs dans le même canal. Ceci est équivalent à un MaxPool avec noyau\_forme égale aux dimensions spatiales de l'entrée.

### Entrées {#inputs-13}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### Produits {#outputs-13}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-6}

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

### Type de données Contraintes {#data-type-constraints-12}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## Pois moyen {#averagepool}

La PoolMoyenne consomme un tenseur d'entrée X et applique le pooling moyen au tenseur en fonction de la taille du noyau, de la taille des brins et de la longueur du rembourrage. La mise en commun moyenne consiste à calculer la moyenne sur toutes les valeurs d'un sous-ensemble de tenseur d'entrée en fonction de la taille du noyau, et à réduire l'échantillonnage des données en tenseur de sortie Y pour un traitement ultérieur. Le calcul de la forme spatiale de sortie diffère selon que le rembourrage explicite (lorsqu'on utilise des rembourrages) ou automatique (lorsqu'on utilise auto\_pad) est utilisé. Seul un rembourrage explicite est utilisé

### Entrées {#inputs-14}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### Produits {#outputs-14}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-7}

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

### Type de données Contraintes {#data-type-constraints-13}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## GlobalA moyennePool {#globalaveragepool}

GlobalA moyennePool consomme un tenseur d'entrée X et applique le pooling moyen sur les valeurs dans le même canal. Ceci est équivalent à un MediumPool avec noyau\_forme égale aux dimensions spatiales du tenseur d'entrée.

### Entrées {#inputs-15}

- entrée:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(1,7\]
        - width∈(1,7\]

### Produits {#outputs-15}

- sortie:T1
    - shape:\[batch,channel,height,width\]

### Attributs {#attributes-8}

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

### Type de données Contraintes {#data-type-constraints-14}

- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)

## Pow {#pow}

Z = opération d'exposentiation X^Y, en prenant les données d'entrée (tenseur) et les exposants, et en produisant une donnée de sortie (tenseur)

### Entrées {#inputs-16}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- Y:T2
    - shape:\[1\]
        - Currently only 0, 1, 2, 3, 0.5, -0.5 are supported

### Produits {#outputs-16}

- Z:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-15}

- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)

### Autres services d ' appui {#other-support-11}

- Multi-core : Pas encore pris en charge

## RéduireMax {#reducemax}

Obtient la valeur maximale le long de la direction du canal du tenseur d'entrée

### Entrées {#inputs-17}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### Produits {#outputs-17}

- sortie:T1
    - shape:\[batch,1,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-16}

- T1:float16(Teneur)

### Autres services d ' appui {#other-support-12}

- Multi-core : Pas encore pris en charge
{% endraw %}
