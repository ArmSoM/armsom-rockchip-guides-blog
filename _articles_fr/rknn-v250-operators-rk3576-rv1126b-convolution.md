---
title: RKNN2 V2.5.0 · RK3576/RV1126B:Basique et convolution
description: RKNN2 V2.5.0 · RK3576/RV1126B:Basique et convolution · Paramètres et contraintes d'opérateur complets à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Basique et convolution · Paramètres et contraintes d'opérateur complets à partir de la source V2.5.0.
translation_key: rknn-v250-operators-rk3576-rv1126b-convolution
slug: rknn-v250-operators-rk3576-rv1126b-convolution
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

Pages sources: CN 220-230; EN 227-237.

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

**RKNN2 V2.5.0 · RK3576/RV1126B:Basique et convolution**

[RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3576-rv1126b-recurrent-pooling/)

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

## RK3576/RV1126B {#rk3576rv1126b}

## Ajouter {#add}

Effectue un ajout binaire par élément(C=A+B), en supportant la radiodiffusion multidirectionnelle de style NumPy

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

- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)

### Autres services d ' appui {#other-support}

- Multi-core: RK3576 supporté / RV1126B non supporté

## AjouterRelu {#addrelu}

Ajout et relu du calcul fusionné, C=Relu(A+B)

### Entrées {#inputs-1}

- Même chose que Ajouter

### Produits {#outputs-1}

- Même chose que Ajouter

### Autres services d ' appui {#other-support-1}

- Multi-core: RK3576 supporté / RV1126B non supporté

## LotNormalisation {#batchnormalization}

Effectue la normalisation des lots sur le tenseur d'entrée selon la description en https://arxiv.org/abs/1502.03167

### Entrées {#inputs-2}

- entrée:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-2}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-1}

- T1:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes}

- epsilon: flotteur (valeur par défaut = 1e-5)
    - A real number added when dividing by the standard deviation to prevent division by 0
    - epsilon∈(0,∞\]
- dynamique: flood
    - Sliding average parameters during training

### Autres services d ' appui {#other-support-2}

- Multi-core : Pas encore pris en charge

## Concat {#concat}

Concaténer une séquence de vecteurs en un seul vecteur le long de l'axe spécifié par axe. Tous les vecteurs doivent avoir la même taille, sauf dans la dimension de l'axe.

### Entrées {#inputs-3}

- input\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Produits {#outputs-3}

- sortie :T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Type de données Contraintes {#data-type-constraints-2}

- T:int8(Tensor), flocons16(Tensor)

### Attributs {#attributes-1}

- axeint64
    - axis∈{0,1,2,3}

## Convolution {#convolution}

Convolution

### Entrées {#inputs-4}

- input\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- Poids:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### Produits {#outputs-4}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Attributs {#attributes-2}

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
    - dilations\_h∈\[1,31\]
    - dilations\_w∈\[1,31\]

### Type de données Contraintes {#data-type-constraints-3}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-3}

- Multi-core: RK3576 supporté / RV1126B non supporté

## Convolution de profondeur {#depthwise-convolution}

Convolution séparable dans le sens de la profondeur

### Entrées {#inputs-5}

- input\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- Poids:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,8\]
        - kernel\_w∈\[1,8\]
    - Quantization support
        - per-layer
        - per-channel

### Produits {#outputs-5}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Attributs {#attributes-3}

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

### Type de données Contraintes {#data-type-constraints-4}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-4}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionRelu {#convolutionrelu}

Calcul par convolution et par fusion de Relu, Output=Relu(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-5}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionClip {#convolutionclip}

Calcul par fusion de convolution et de clip, Output=Clip(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-6}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionPRelu/LeakyRelu {#convolutionpreluleakyrelu}

Convolution et calcul fondu de PRelu/LeakyRelu, sortie = PRelu(Conv(Input)) ou sortie = LeakyRelu(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-7}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionAjouter {#convolutionadd}

Convolution et ajout de calcul fusionné, Output=Add(Conv(Input0),Input1). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-8}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionSigmoïde {#convolutionsigmoid}

Calcul par convolution et fusion de Sigmoïde, sortie = Sigmoïde(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-9}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionTanh {#convolutiontanh}

Calcul par convolution et par fusion de Tanh, Output=Tanh(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-10}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionSoftplus {#convolutionsoftplus}

Calcul fusionné de convolution et de Softplus, Output=Softplus(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-11}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionHardSigmoïde {#convolutionhardsigmoid}

Calcul par convolution et fusion de HardSigmoïde, sortie = HardSigmoïde(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-12}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionHardSwish {#convolutionhardswish}

Calcul fusionné par convolution et par hardSwish, Output=HardSwish(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-13}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionElu {#convolutionelu}

Calcul par convolution et par fusion d'Elu, Output=Elu(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-14}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionSwish {#convolutionswish}

Calcul par convolution et fusion de Swish, Output=Swish(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-15}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionMish {#convolutionmish}

Calcul par fusion de convolution et de mish, Output=Mish(Conv(Input)). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-16}

- Multi-core: RK3576 supporté / RV1126B non supporté

## ConvolutionAddRelu {#convolutionaddrelu}

Convolution et calcul fusionné avec Add et Relu, Output=Relu(Add(Conv(Input0),Input1). Les contraintes de description et de spécification sont les mêmes que celles de Convolution

### Autres services d ' appui {#other-support-17}

- Multi-core: RK3576 supporté / RV1126B non supporté

## Transposez {#convtranspose}

Convolution transposée

### Entrées {#inputs-6}

- input\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- Poids:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### Produits {#outputs-6}

- sortie:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### Attributs {#attributes-4}

- Les étapes:int(strides\_h,strides\_w)
    - stride\_h∈\[1,8\]
    - stride\_w∈\[1,8\]
- pads:int(pads\_top,pads\_left,pads\_bottom,pads\_right) Remarque lors de la mise en place du pad: kernel\_hdilations\_h-dilations\_h-pads\_top&lt;0 n'est pas prise en charge; kernel\_wdilations\_w- dilations\_w-pads\_left&lt;0 n'est pas prise en charge; stride\_h(hight-1)-pads\_top+1&lt;output\_h n'est pas pris en charge; stride\_w(width-1)-pads\_left+1&lt;output\_w n'est pas pris en charge
    - pads\_top∈\[0,15\]
    - pads\_left∈\[0,15\]
    - pads\_bottom∈\[0,15\]
    - pads\_right∈\[0,15\]
- Groupe:int
    - group: only 1 is supported; num\_output is supported if and only if num\_input=num\_output
- dilatations:int(dilatations\_h, dilatations\_w)
    - dilations\_h∈\[1,32\]
    - dilations\_w∈\[1,32\]
    - When dilation is not equal to (1,1), only kernel=(1,1) is supported

### Type de données Contraintes {#data-type-constraints-5}

- T1:int8(Tensor), flocons16(Tensor)

### Autres services d ' appui {#other-support-18}

- Multi-core : Pas encore pris en charge

## ConvTranposeRelu {#convtranposerelu}

Calcul par fusion ConvTranspose et Relu, Output=Relu(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeClip {#convtranposeclip}

Calcul de ConvTranspose et Clip fusionné, Output=Clip(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposePRelu/LeakyRelu {#convtranposepreluleakyrelu}

ConvTranspose et calcul fondu de PRelu/LeakyRelu, Output=PRELU(ConvTranspose(Input)) ou Output= LeakyRelu(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeAdd {#convtranposeadd}

ConvTranspose et ajoute le calcul fusionné, Output=Add(ConvTranspose(Input0),Input1). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeSigmoïde {#convtranposesigmoid}

Calcul par fusion de convTranspose et sigmoïde, sortie = sigmoïde(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeTanh {#convtranposetanh}

Calcul ConvTranspose et Tanh fusionné, Output=Tanh(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeSoftplus {#convtranposesoftplus}

Calcul par fusion ConvTranspose et Softplus, Output=Softplus(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeHardSigmoïde {#convtranposehardsigmoid}

Calcul par fusion de ConvTranspose et HardSigmoïde, sortie = HardSigmoïde(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeHardSwish {#convtranposehardswish}

Calcul par fusion de ConvTranspose et HardSwish, sortie=HardSwish(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeElu {#convtranposeelu}

Calcul par convTranspose et par fusion d'Elu, Output=Elu(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeSwish {#convtranposeswish}

Calcul par fusion de ConvTranspose et Swish, Output=Swish(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

## ConvTranposeMish {#convtranposemish}

Calcul par fusion de ConvTranspose et de Mish, Output=Mish(ConvTranspose(Input)). Les contraintes de description et de spécification sont les mêmes que ConvTranspose

{% endraw %}
