---
title: 'RKNN Compiler V2.3.2 Spécifications complètes de l''opérateur: Sept groupes de plate-forme NPU, CPU et I/O Limites'
description: Opérateurs spécifiques à la plate-forme, types de données, quantification, radiodiffusion, attributs, formules et matrices d'alignement à zéro copie, avec ambiguïtés de source divulguées pour l'adaptation ArmSoM.
translation_key: 095-rockchip-rknn-compiler-operators
slug: 095-rockchip-rknn-compiler-operators
lang: fr
date: '2026-10-22'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RKNN
- NPU
- RK3588
- RK3576
excerpt: Opérateurs spécifiques à la plate-forme, types de données, quantification, radiodiffusion, attributs, formules et matrices d'alignement à zéro copie, avec ambiguïtés de source divulguées pour l'adaptation ArmSoM.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RKNN Compiler V2.3.2 Spécifications complètes de l'opérateur: Sept groupes de plate-forme NPU, CPU et I/O Limites

Cette référence technique complète suit RK-YH-YF-418 / V2.3.2. Il couvre sept groupes de plate-formes NPU : RK3566/RK3568, RK3588, RK3562, RV1103/RV1106, RK3576/RV1126B, RK2118 et RV1103B/RV1106B, ainsi que les opérateurs de processeurs et les restrictions d'entrées/sorties du modèle. Les PDF des répertoires chinois et anglais ont tous deux 343 pages et des hachages SHA-256 identiques; leur texte actuel est chinois, sans original anglais distinct. L'anglais, le russe et l'allemand traduisent pleinement cette source chinoise. Les quatre versions réutilisent les mêmes chiffres originaux chinois; ils ne sont pas présentés comme des chiffres en anglais. Il s'agit d'une référence d'adaptation de plate-forme ArmSoM uniquement : vérifier les cartes SoC, RKNN-Toolkit2/Compiler/Runtime versions, SDK/BSP, pilote noyau, quantification, modèles et interfaces à copie zéro. La source ne prescrit pas une version du noyau pour chaque opérateur et ne prouve pas le support sur chaque carte ArmSoM. Aucune exécution du modèle, mesure de la performance ou validation matérielle n'a été effectuée.

[ArmSoM Docs](https://docs.armsom.org/) · [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [NOTES EDITORIELS](/docs/rockchip-rknn-compiler-operators/EDITORIAL-NOTES.md)



<!-- PDF p.9 -->

## Historique des changements de logiciels {#software-change-history}



<!-- PDF p.9 -->

### 2.1 V2.3.2 {#21-v232}


- (1) Ajout de la documentation pour RV1126B.
- (2) Ajout de la documentation pour RV1106B.
- (3) Mise à jour des limites des paramètres ConvDilation sur toutes les plateformes.
- 4) Mise à jour des limites de l'opérateur Redimensionner.


<!-- PDF p.9 -->

### 2.2 V2.3.0 {#22-v230}


- (1) Ajout de la documentation du mode exNorm moyen&#95;var sur RK3576/RK3588/RK3562/RK3568.
- (2) Prise en charge des OP MAX/MIN Diffusion sur toutes les plateformes.
- (3) Modification des limites de RK3576 Softmax.


<!-- PDF p.10 -->

### 2.3 V2.2.0 {#23-v220}


- (1) Changement des limites de softmax sur toutes les plates-formes sauf rk3568; ajout de softmax fractionnement.
- (2) Ajout du support RMSNorm sur RK3576, RK3588, RK3562 et RK3568.


<!-- PDF p.10 -->

### 2.4 V2.1.0 {#24-v210}


- (1) Ajout de la documentation RK2118.
- (2) Ajout de la documentation RV1103B.
- (3) Mise à jour des spécifications de l'opérateur sur toutes les plateformes.
- (4) Ajout des spécifications de l'opérateur RK3576, y compris Hardmax et ConvLut.
- (5) Support RK2118 exConvStreaming.
- (6) Ajout du support d'optimisation FlashAttentionV2 à exSDPA sur RK3562/RK3576.


<!-- PDF p.10 -->

### 2,5 V2.0.0-bêta {#25-v200beta}


- (1) Ajout de spécifications d'opérateur supporté pour RK3576.
- (2) Ajout de spécifications matérielles pour exSDPAttention et exMatMul sur RK3588/RK3562/RK3576.
- (3) Ajout de la prise en charge par l'opérateur CPU pour Floor, Mod, And, GatherElements et exMeanVarianceNormalization.
- (4) Ajout de spécifications d'opérateur supporté pour RK2118.


<!-- PDF p.11 -->

## Spécifications de l'opérateur NPU {#npu-operator-specifications}



<!-- PDF p.12 -->

### 3.1 RK3566/RK3568 {#31-rk3566rk3568}



<!-- PDF p.12 -->

#### 3.1.1 Ajouter {#311-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.12 -->

#### 3.1.2 AjouterRelu {#312-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.13 -->

#### 3.1.3 LotNormalisation {#313-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


<!-- PDF p.13 -->

#### 3.1.4 Concat {#314-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axeint64
  - axe


<!-- PDF p.14 -->

#### 3.1.5 Convolution {#315-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.15 -->

#### 3.1.6 Convolution en profondeur {#316-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.16 -->

#### 3.1.7 ConvolutionRelu {#317-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.16 -->

#### 3.1.8 Clip de convolution {#318-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.16 -->

#### 3.1.9 ConvolutionPRelu/LeakyRelu {#319-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.16 -->

#### 3.1.10 ConvolutionAjouter {#3110-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.16 -->

#### 3.1.11 ConvolutionSigmoïde {#3111-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.16 -->

#### 3.1.12 ConvolutionTanh {#3112-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.13 ConvolutionSoftplus {#3113-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.14 ConvolutionHardSigmoïde {#3114-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.15 ConvolutionHardSwish {#3115-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.16 ConvolutionElu {#3116-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.17 ConvolutionSwish {#3117-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.18 ConvolutionMish {#3118-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.17 -->

#### 3.1.19 ConvolutionAddRelu {#3119-convolutionaddrelu}



Convolution fused, calcul d'ajout et de relu, Output=Relu(Add(Conv(Input0),Input1)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.18 -->

#### 3.1.20 Transfrontail {#3120-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h supporte seulement 1,2,4,8.
  - stride&#95;w supporte seulement 1,2,4,8.
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.19 -->

#### 3.1.21 ConvTranposeRelu {#3121-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.19 -->

#### 3.1.22 Clip conv. {#3122-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.19 -->

#### 3.1.23 ConvTranposePRelu/LeakyRelu {#3123-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.19 -->

#### 3.1.24 Ajouter une solution de rechange {#3124-convtranposeadd}



ConvTranpose et ajouter le calcul, Output=Add(ConvTranpose(Input0),Input1).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.19 -->

#### 3.1.25 ConvTranposeSigmoïde {#3125-convtranposesigmoid}



Calcul de ConvTranpose et Sigmoïde, sortie = Sigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.26 ConvTranposeTanh {#3126-convtranposetanh}



Calcul de ConvTranpose et Tanh, sortie=Tanh(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.27 ConvTranposeSoftplus {#3127-convtranposesoftplus}



Calcul de ConvTranpose et Softplus, sortie=Softplus(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.28 ConvTranposeHardSigmoïde {#3128-convtranposehardsigmoid}



Calcul de ConvTranpose et HardSigmoïde, sortie=HardSigmoïde(ConvTranpose(Input)).



<!-- PDF p.20 -->

#### 3.1.29 ConvTranposeHardSwish {#3129-convtranposehardswish}



Calcul de ConvTranpose et HardSwish, sortie=HardSwish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.30 ConvranposeElu {#3130-convtranposeelu}



Calcul de ConvTranpose et d'Elu, sortie=Elu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.31 ConvTranposeSwish {#3131-convtranposeswish}



Calcul de ConvTranpose et Swish, sortie=Swish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.20 -->

#### 3.1.32 ConvTranposeMish {#3132-convtranposemish}



Calcul de ConvTranpose et de Mish, sortie=Mish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.21 -->

#### 3.1.33 Diviser {#3133-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.21 -->

#### 3.1.34 Élargir {#3134-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.22 -->

#### 3.1.35 GRU {#3135-gru}



Unité de courant à glissière (GRU). Les extensions et variantes GRU sont nommées exGRU; les paramètres marqués (externes) sont exclusifs à exGRU. Les équations suivent:



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- linéaire&#95;avant&#95;reset:int
  - Sélectionne la variante LBR:1(T)ou0(F).
- direction(externe):chaîne
  - Spécifie la direction de traitement du GRU.
  - avant: processus GRU avant.
  - inverse: processus GRU en arrière.
  - bidirectionnel: traite le GRU dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée GRU; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - arrimée à l'intérieur de l'unité GRU; sans restriction, mais un alignement à 8 est recommandé.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.25 -->

#### 3.1.36 Rassemblement {#3136-gather}



Utilise des indices pour sélectionner les entrées de l'entrée X le long de l'axe spécifié et les concatener.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Indices:T2
  - Indices des éléments à rassembler; rang =1.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int(Teneur)


**Attributs**


- axe:int(Teneur)
  - axe
  - Spécifie la dimension d'entrée accessible par Indices.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.25 -->

#### 3.1.37 LSTM {#3137-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2,T3
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T4,T5(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initial&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int32(Teneur)
- T4: flocons (Écaliers)
- T5:int(Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.28 -->

#### 3.1.38 Max {#3138-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.29 -->

#### 3.1.39 Min {#3139-min}



Calcule le minimum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.30 -->

#### 3.1.40 Mul {#3140-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.31 -->

#### 3.1.41 MulRelu {#3141-mulrelu}



D'autres descriptions sont les mêmes que Mul.


- Types de données supportés : même que Mul.


<!-- PDF p.31 -->

#### 3.1.42 Pad {#3142-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.32 -->

#### 3.1.43 MaxPool {#3143-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;
- stockage&#95;order:int64
  - Ordre de conservation préféré:0.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.33 -->

#### 3.1.44 GlobalMaxPool {#3144-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(1,7]
```


- 


```text
width∈(1,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.34 -->

#### 3.1.45 Pois moyen {#3145-averagepool}



MediumPool consomme le tensor X d'entrée et applique le pooling moyen selon la taille du noyau, la taille de la couche et les longueurs du tampon. Il calcule en moyenne toutes les valeurs dans les sous-ensembles du tenseur d'entrée déterminé par le noyau et descend les échantillons en tensor Y de sortie pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.35 -->

#### 3.1.46 Pois moyen mondial {#3146-globalaveragepool}



GlobalA moyennePool applique la mise en commun moyenne aux valeurs dans chaque canal de tensor d'entrée X. Ceci équivaut à la moyennePool avec kernel&#95;shape égal aux dimensions spatiales de la tensor d'entrée.



Entrées&#42;


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.36 -->

#### 3.1.47 Pow {#3147-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.36 -->

#### 3.1.48 Relu {#3148-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.37 -->

#### 3.1.49 Clip/ReLU6 {#3149-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.37 -->

#### 3.1.50 Réplique {#3150-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.38 -->

#### 3.1.51 FuiteRelu {#3151-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.39 -->

#### 3.1.52 Remodelage {#3152-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.39 -->

#### 3.1.53 Redimensionnement {#3153-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).



<!-- PDF p.40 -->

#### 3.1.54 Tranche {#3154-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.41 -->

#### 3.1.55 Séparer {#3155-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.42 -->

#### 3.1.56 Sous-section {#3156-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.42 -->

#### 3.1.57 Tile {#3157-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


<!-- PDF p.43 -->

#### 3.1.58 Transposition {#3158-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=8192,q=2048).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - Unsupported
  - perm=&#91;0,2,3,1&#93;
    - Unsupported
  - perm=&#91;0,2,1,3&#93;
    - Unsupported
  - perm=&#91;0,3,1,2&#93;
    - Unsupported
  - perm=&#91;0,3,2,1&#93;
    - Unsupported
  - perm=&#91;1,0,2,3&#93;
    - Unsupported
  - perm=&#91;1,0,3,2&#93;
    - Unsupported
  - perm=&#91;1,2,0,3&#93;
    - Unsupported
  - perm=&#91;1,2,3,0&#93;
    - Unsupported
  - perm=&#91;1,3,0,2&#93;
    - Unsupported
  - perm=&#91;1,3,2,0&#93;
    - Unsupported
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,h1%4=0)
  - perm=&#91;2,1,3,0&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,h1%4=0)
  - perm=&#91;2,0,3,1&#93;
    - Unsupported
  - perm=&#91;2,0,1,3&#93;
    - Unsupported
  - perm=&#91;2,3,1,0&#93;
    - Unsupported
  - perm=&#91;2,3,0,1&#93;
    - Unsupported
  - perm=&#91;3,0,2,1&#93;
    - Unsupported
  - perm=&#91;3,0,1,1,2&#93;
    - Unsupported
  - perm=&#91;3,2,0,1&#93;
    - Unsupported
  - perm=&#91;3,2,1,0&#93;
    - Unsupported
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,w1%4=0)
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,w1%4=0)


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.45 -->

#### 3.1.59 Sigmoïde {#3159-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.45 -->

#### 3.1.60 Tanh {#3160-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.46 -->

#### 3.1.61 Plus doux {#3161-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.46 -->

#### 3.1.62 Sigmoïde dur {#3162-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.46 -->

#### 3.1.63 Swish dur {#3163-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.47 -->

#### 3.1.64 Élu {#3164-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.47 -->

#### 3.1.65 exSwish {#3165-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.48 -->

#### 3.1.66 exMish {#3166-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.48 -->

#### 3.1.67 exGelu {#3167-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.49 -->

#### 3.1.68 exSwooshR {#3168-exswooshr}



Applique la fonction suivante de https://arxiv.org/abs/2310.11230 en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie.



```text
SwooshR(x)=log(1+exp(x－1))－0.08x－0.313261687
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.49 -->

#### 3.1.69 exSwooshL {#3169-exswooshl}



Applique la fonction suivante de https://arxiv.org/abs/2310.11230 en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie.



```text
SwooshL(x)=log(1+exp(x－4))－0.08x－0.035
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.50 -->

#### 3.1.70 Dans {#3170-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)


<!-- PDF p.51 -->

#### 3.1.71 exGlu {#3171-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


<!-- PDF p.51 -->

#### 3.1.72 exMatMul {#3172-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


<!-- PDF p.52 -->

#### 3.1.73 exNorm {#3173-exnorm}



Applique la normalisation aux données d'entrée. Actuellement, il prend en charge LayerNormlization, RMSnormization et MeanVarianceNormalization:



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



Ici x est le vecteur d'entrée. μ et ε2 sont la moyenne et la variance du vecteur d'entrée:



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS est le carré moyen racine du vecteur d'entrée:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



La variation est la variance équivalente du vecteur d'entrée:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



ε est une petite valeur empêchant la division par zéro. W et B sont des paramètres optionnels.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- W(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- B(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- epsilon:float(par défaut 1e‐05)
  - valeur d'epsilon utilisée pour empêcher la division par 0.
- mode:chaîne
  - Prend en charge trois modes de normalisation sélectionnables : calque, rms et mean&#95;var.
- axes:int64&#91;&#93;(par défaut &#91;1&#93;)
  - Axes de normalisation : actuellement, seuls &#91;1&#93; et &#91;12,3&#93; sont pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.53 -->

#### 3.1.74 exWindow {#3174-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.56 -->

### 3.2 RK3588 {#32-rk3588}



<!-- PDF p.56 -->

#### 3.2.1 Ajouter {#321-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.57 -->

#### 3.2.2 AjouterRelu {#322-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.57 -->

#### 3.2.3 LotNormalisation {#323-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.58 -->

#### 3.2.4 Concat {#324-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axeint64
  - axe


<!-- PDF p.58 -->

#### 3.2.5 Convolution {#325-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.59 -->

#### 3.2.6 Convolution de profondeur {#326-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.60 -->

#### 3.2.7 ConvolutionRelu {#327-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.61 -->

#### 3.2.8 Clip de convolution {#328-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.61 -->

#### 3.2.9 ConvolutionPRelu/LeakyRelu {#329-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.61 -->

#### 3.2.10 ConvolutionAjouter {#3210-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.61 -->

#### 3.2.11 ConvolutionSigmoïde {#3211-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.62 -->

#### 3.2.12 Convolutiontanh {#3212-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.62 -->

#### 3.2.13 ConvolutionSoftplus {#3213-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.62 -->

#### 3.2.14 ConvolutionHardSigmoïde {#3214-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.62 -->

#### 3.2.15 ConvolutionHardSwish {#3215-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.63 -->

#### 3.2.16 ConvolutionElu {#3216-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.63 -->

#### 3.2.17 ConvolutionSwish {#3217-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.63 -->

#### 3.2.18 ConvolutionMish {#3218-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.63 -->

#### 3.2.19 ConvolutionAddRelu {#3219-convolutionaddrelu}



Convolution fused, calcul d'ajout et de relu, Output=Relu(Add(Conv(Input0),Input1)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.64 -->

#### 3.2.20 Transférer {#3220-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h supporte seulement 1,2,4,8.
  - stride&#95;w supporte seulement 1,2,4,8.
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.65 -->

#### 3.2.21 ConvTranposeRelu {#3221-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.65 -->

#### 3.2.22 Poignée de translation convexe {#3222-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.65 -->

#### 3.2.23 ConvTranposePRelu/LeakyRelu {#3223-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.65 -->

#### 3.2.24 Ajouter une solution de rechange {#3224-convtranposeadd}



ConvTranpose et ajouter le calcul, Output=Add(ConvTranpose(Input0),Input1).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.25 ConvTranposeSigmoïde {#3225-convtranposesigmoid}



Calcul de ConvTranpose et Sigmoïde, sortie = Sigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.26 ConvTranposeTanh {#3226-convtranposetanh}



Calcul de ConvTranpose et Tanh, sortie=Tanh(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.27 ConvTranposeSoftplus {#3227-convtranposesoftplus}



Calcul de ConvTranpose et Softplus, sortie=Softplus(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.28 ConvTranposeHardSigmoïde {#3228-convtranposehardsigmoid}



Calcul de ConvTranpose et HardSigmoïde, sortie=HardSigmoïde(ConvTranpose(Input)).



<!-- PDF p.66 -->

#### 3.2.29 ConvTranposeHardSwish {#3229-convtranposehardswish}



Calcul de ConvTranpose et HardSwish, sortie=HardSwish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.30 ConvranposeElu {#3230-convtranposeelu}



Calcul de ConvTranpose et d'Elu, sortie=Elu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.66 -->

#### 3.2.31 ConvTranposeSwish {#3231-convtranposeswish}



Calcul de ConvTranpose et Swish, sortie=Swish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.67 -->

#### 3.2.32 ConvTranposeMish {#3232-convtranposemish}



Calcul de ConvTranpose et de Mish, sortie=Mish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.67 -->

#### 3.2.33 Diviser {#3233-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.68 -->

#### 3.2.34 Élargir {#3234-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.68 -->

#### 3.2.35 GRU {#3235-gru}



Unité de courant à glissière (GRU). Les extensions et variantes GRU sont nommées exGRU; les paramètres marqués (externes) sont exclusifs à exGRU. Les équations suivent:



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- linéaire&#95;avant&#95;reset:int
  - Sélectionne la variante LBR:1(T)ou0(F).
- direction(externe):chaîne
  - Spécifie la direction de traitement du GRU.
  - avant: processus GRU avant.
  - inverse: processus GRU en arrière.
  - bidirectionnel: traite le GRU dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée GRU; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - arrimée à l'intérieur de l'unité GRU; sans restriction, mais un alignement à 8 est recommandé.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.71 -->

#### 3.2.36 Rassemblement {#3236-gather}



Utilise des indices pour sélectionner les entrées de l'entrée X le long de l'axe spécifié et les concatener.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Indices:T2
  - Indices des éléments à rassembler; rang =1.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int(Teneur)


**Attributs**


- axe:int(Teneur)
  - axe
  - Spécifie la dimension d'entrée accessible par Indices.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.72 -->

#### 3.2.37 Fûtmax {#3237-hardmax}



**Produits**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
axis=1,height∗width<16384;
```


- axe=3/‐1,canal*hauteur&lt;16384; également soumis à des limites de spécification transposables.
- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe durmax :1,3/‐1, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.72 -->

#### 3.2.38 LSTM {#3238-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2,T3
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T4,T5(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initial&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int32(Teneur)
- T4: flocons (Écaliers)
- T5:int(Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.75 -->

#### 3.2.39 Max {#3239-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.76 -->

#### 3.2.40 Min {#3240-min}



Calcule le minimum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.77 -->

#### 3.2.41 Mul {#3241-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.78 -->

#### 3.2.42 MulRelu {#3242-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.78 -->

#### 3.2.43 Pad {#3243-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;begin, canal&#95;begin, hauteur&#95;begin, largeur&#95;begin, batch&#95;end, chan‐nel&#95;end, hauteur&#95;end,


largeur&#95;end&#93;


- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.79 -->

#### 3.2.44 MaxPool {#3244-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;
- stockage&#95;order:int64
  - Ordre de conservation préféré:0.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.80 -->

#### 3.2.45 GlobalMaxPool {#3245-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.81 -->

#### 3.2.46 Pois moyen {#3246-averagepool}



MediumPool consomme le tensor X d'entrée et applique le pooling moyen selon la taille du noyau, la taille de la couche et les longueurs du tampon. Il calcule en moyenne toutes les valeurs dans les sous-ensembles du tenseur d'entrée déterminé par le noyau et descend les échantillons en tensor Y de sortie pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.82 -->

#### 3.2.47 GlobalA moyennePool {#3247-globalaveragepool}



GlobalA moyennePool applique la mise en commun moyenne aux valeurs dans chaque canal de tensor d'entrée X. Ceci équivaut à la moyennePool avec kernel&#95;shape égal aux dimensions spatiales de la tensor d'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.83 -->

#### 3.2.48 Pow {#3248-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.83 -->

#### 3.2.49 Relu {#3249-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.84 -->

#### 3.2.50 Clip/ReLU6 {#3250-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.85 -->

#### 3.2.51 Réplique {#3251-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.85 -->

#### 3.2.52 FuiteRelu {#3252-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.86 -->

#### 3.2.53 Remodelage {#3253-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.86 -->

#### 3.2.54 Redimensionnement {#3254-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).


- Coopération multi-core: sans soutien.


<!-- PDF p.88 -->

#### 3.2.55 Tranche {#3255-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.88 -->

#### 3.2.56 Softmax {#3256-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.89 -->

#### 3.2.57 exSoftmax13 {#3257-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.90 -->

#### 3.2.58 exSoftmaxMask {#3258-exsoftmaxmask}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.
- masque(facultatif):T1
  - forme:&#91;1,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.
- valeur de masque&#95;:int64
  - Valeurs nécessitant un masque :0,1.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.91 -->

#### 3.2.59 Séparer {#3259-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.91 -->

#### 3.2.60 Sous-section {#3260-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.92 -->

#### 3.2.61 Tile {#3261-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.93 -->

#### 3.2.62 Transposition {#3262-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=8192,q=2048).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.95 -->

#### 3.2.63 Sigmoïde {#3263-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.95 -->

#### 3.2.64 Tanh {#3264-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.96 -->

#### 3.2.65 Plus doux {#3265-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.96 -->

#### 3.2.66 Sigmoïde dur {#3266-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.97 -->

#### 3.2.67 HardSwish {#3267-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.97 -->

#### 3.2.68 Élu {#3268-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.98 -->

#### 3.2.69 exSwish {#3269-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.98 -->

#### 3.2.70 exMish {#3270-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.99 -->

#### 3.2.71 exGelu {#3271-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.99 -->

#### 3.2.72 exSwooshR {#3272-exswooshr}



Applique la fonction suivante de https://arxiv.org/abs/2310.11230 en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie.



```text
SwooshR(x)=log(1+exp(x－1))－0.08x－0.313261687
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.100 -->

#### 3.2.73 exSwooshL {#3273-exswooshl}



Applique la fonction suivante de https://arxiv.org/abs/2310.11230 en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie.



```text
SwooshL(x)=log(1+exp(x－4))－0.08x－0.035
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.100 -->

#### 3.2.74 où {#3274-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)


<!-- PDF p.101 -->

#### 3.2.75 exGlu {#3275-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.102 -->

#### 3.2.76 exMatMul {#3276-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.103 -->

#### 3.2.77 exNorm {#3277-exnorm}



Applique la normalisation aux données d'entrée. Actuellement, il prend en charge LayerNormlization, RMSnormization et MeanVarianceNormalization:



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



Ici x est le vecteur d'entrée. μ et ε2 sont la moyenne et la variance du vecteur d'entrée:



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS est le carré moyen racine du vecteur d'entrée:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



La variation est la variance équivalente du vecteur d'entrée:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



ε est une petite valeur empêchant la division par zéro. W et B sont des paramètres optionnels.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- W(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- B(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- epsilon:float(par défaut 1e‐05)
  - valeur d'epsilon utilisée pour empêcher la division par 0.
- mode:chaîne
  - Prend en charge trois modes de normalisation sélectionnables : calque, rms et mean&#95;var.
- axes:int64&#91;&#93;(par défaut &#91;1&#93;)
  - Axes de normalisation : actuellement, seuls &#91;1&#93; et &#91;12,3&#93; sont pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.104 -->

#### 3.2.78 exSDPAttention {#3278-exsdpattention}



Calcule l'attention à l'échelle du produit point (SDPA) entre la requête, la clé et la valeur.



**Inputs**


- requête :T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- clé:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- valeur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- masque(facultatif):T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
- Échelle(facultative):T3


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.105 -->

#### 3.2.79 exWindow {#3279-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.108 -->

### 3.3 RK3562 {#33-rk3562}



<!-- PDF p.108 -->

#### 3.3.1 Ajouter {#331-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.108 -->

#### 3.3.2 AjouterRelu {#332-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.109 -->

#### 3.3.3 LotNormalisation {#333-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


<!-- PDF p.109 -->

#### 3.3.4 Concat {#334-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axeint64
  - axe


<!-- PDF p.110 -->

#### 3.3.5 Convolution {#335-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.111 -->

#### 3.3.6 Convolution de profondeur {#336-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.112 -->

#### 3.3.7 ConvolutionRelu {#337-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.112 -->

#### 3.3.8 Clip de convolution {#338-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.112 -->

#### 3.3.9 ConvolutionPRelu/LeakyRelu {#339-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.112 -->

#### 3.3.10 ConvolutionAjouter {#3310-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.112 -->

#### 3.3.11 ConvolutionSigmoïde {#3311-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.112 -->

#### 3.3.12 ConvolutionTanh {#3312-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.13 ConvolutionSoftplus {#3313-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.14 ConvolutionHardSigmoïde {#3314-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.15 ConvolutionHardSwish {#3315-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.16 ConvolutionElu {#3316-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.17 ConvolutionSwish {#3317-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.18 ConvolutionMish {#3318-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.113 -->

#### 3.3.19 ConvolutionAddRelu {#3319-convolutionaddrelu}



Convolution fused, calcul d'ajout et de relu, Output=Relu(Add(Conv(Input0),Input1)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.114 -->

#### 3.3.20 Convulsions {#3320-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h=&#91;1,8&#93;
  - stride&#95;w -&#91;1,8&#93;
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.115 -->

#### 3.3.21 ConvTranposeRelu {#3321-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.115 -->

#### 3.3.22 Conv.TranposeClip {#3322-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.115 -->

#### 3.3.23 ConvTranposePRelu/LeakyRelu {#3323-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.115 -->

#### 3.3.24 Ajouter un terme à la phrase "ConvTranposeAdd" {#3324-convtranposeadd}



ConvTranpose et ajouter le calcul, Output=Add(ConvTranpose(Input0),Input1).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.115 -->

#### 3.3.25 Sigmoïde convulsif {#3325-convtranposesigmoid}



Calcul de ConvTranpose et Sigmoïde, sortie = Sigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.26 ConvTranposeTanh {#3326-convtranposetanh}



Calcul de ConvTranpose et Tanh, sortie=Tanh(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.27 ConvTranposeSoftplus {#3327-convtranposesoftplus}



Calcul de ConvTranpose et Softplus, sortie=Softplus(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.28 ConvTranposeHardSigmoïde {#3328-convtranposehardsigmoid}



Calcul de ConvTranpose et HardSigmoïde, sortie=HardSigmoïde(ConvTranpose(Input)).



<!-- PDF p.116 -->

#### 3.3.29 ConvTranposeHardSwish {#3329-convtranposehardswish}



Calcul de ConvTranpose et HardSwish, sortie=HardSwish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.30 ConvranposeElu {#3330-convtranposeelu}



Calcul de ConvTranpose et d'Elu, sortie=Elu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.31 ConvTranposeSwish {#3331-convtranposeswish}



Calcul de ConvTranpose et Swish, sortie=Swish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.116 -->

#### 3.3.32 ConvTranposeMish {#3332-convtranposemish}



Calcul de ConvTranpose et de Mish, sortie=Mish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.117 -->

#### 3.3.33 Divisé {#3333-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.117 -->

#### 3.3.34 Élargir {#3334-expand}



**Inputs**


- entrée1:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.118 -->

#### 3.3.35 GRU {#3335-gru}



Unité de courant à glissière (GRU). Les extensions et variantes GRU sont nommées exGRU; les paramètres marqués (externes) sont exclusifs à exGRU. Les équations suivent:



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- linéaire&#95;avant&#95;reset:int
  - Sélectionne la variante LBR:1(T)ou0(F).
- direction(externe):chaîne
  - Spécifie la direction de traitement du GRU.
  - avant: processus GRU avant.
  - inverse: processus GRU en arrière.
  - bidirectionnel: traite le GRU dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée GRU; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - arrimée à l'intérieur de l'unité GRU; sans restriction, mais un alignement à 8 est recommandé.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.120 -->

#### 3.3.36 Rassemblement {#3336-gather}



Utilise des indices pour sélectionner les entrées de l'entrée X le long de l'axe spécifié et les concatener.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Indices:T2
  - Indices des éléments à rassembler; rang =1.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int(Teneur)


**Attributs**


- axe:int(Teneur)
  - axe
  - Spécifie la dimension d'entrée accessible par Indices.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.121 -->

#### 3.3.37 Fûtmax {#3337-hardmax}



**Produits**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
axis=1,height∗width<16384;
```


- axe=3/‐1,canal*hauteur&lt;16384; également soumis à des limites de spécification transposables.
- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe durmax :1,3/‐1, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.122 -->

#### 3.3.38 LSTM {#3338-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T2
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T2
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T2(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initial&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int32(Teneur)
- T4: flocons (Écaliers)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.125 -->

#### 3.3.39 Max {#3339-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.126 -->

#### 3.3.40 Mul {#3340-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.126 -->

#### 3.3.41 MulRelu {#3341-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.127 -->

#### 3.3.42 Pad {#3342-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.128 -->

#### 3.3.43 MaxPool {#3343-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;
- stockage&#95;order:int64&#91;&#93;
  - Ordre de conservation préféré:0.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.129 -->

#### 3.3.44 GlobalMaxPool {#3344-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.130 -->

#### 3.3.45 Pois moyen {#3345-averagepool}



MediumPool consomme le tensor X d'entrée et applique le pooling moyen selon la taille du noyau, la taille de la couche et les longueurs du tampon. Il calcule en moyenne toutes les valeurs dans les sous-ensembles du tenseur d'entrée déterminé par le noyau et descend les échantillons en tensor Y de sortie pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.131 -->

#### 3.3.46 Pois moyen à l'échelle mondiale {#3346-globalaveragepool}



GlobalA moyennePool applique la mise en commun moyenne aux valeurs dans chaque canal de tensor d'entrée X. Ceci équivaut à la moyennePool avec kernel&#95;shape égal aux dimensions spatiales de la tensor d'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.132 -->

#### 3.3.47 Pow {#3347-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.132 -->

#### 3.3.48 Relu {#3348-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.133 -->

#### 3.3.49 Clip/ReLU6 {#3349-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.133 -->

#### 3.3.50 Réplique {#3350-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.134 -->

#### 3.3.51 FuiteRelu {#3351-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.135 -->

#### 3.3.52 Remodelage {#3352-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.135 -->

#### 3.3.53 Redimensionnement {#3353-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).



<!-- PDF p.136 -->

#### 3.3.54 Tranche {#3354-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.137 -->

#### 3.3.55 Softmax {#3355-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.138 -->

#### 3.3.56 exSoftmax13 {#3356-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.138 -->

#### 3.3.57 exSoftmaxMask {#3357-exsoftmaxmask}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.
- masque(facultatif):T1
  - forme:&#91;1,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.
- valeur de masque&#95;:int64
  - Valeurs nécessitant un masque :0,1.


<!-- PDF p.139 -->

#### 3.3.58 Séparer {#3358-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.140 -->

#### 3.3.59 Sous-section {#3359-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


<!-- PDF p.140 -->

#### 3.3.60 Carreaux {#3360-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


<!-- PDF p.141 -->

#### 3.3.61 Transposition {#3361-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=268435456,q=65536).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.143 -->

#### 3.3.62 Sigmoïde {#3362-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.144 -->

#### 3.3.63 Tanh {#3363-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.144 -->

#### 3.3.64 Softplus {#3364-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.144 -->

#### 3.3.65 Sigmoïde dur {#3365-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.145 -->

#### 3.3.66 Swish dur {#3366-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.145 -->

#### 3.3.67 Élu {#3367-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.146 -->

#### 3.3.68 exSwish {#3368-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.146 -->

#### 3.3.69 exMish {#3369-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.146 -->

#### 3.3.70 exGelu {#3370-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.147 -->

#### 3.3.71 Dans quel cas {#3371-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)


<!-- PDF p.148 -->

#### 3.3.72 exGlu {#3372-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


<!-- PDF p.148 -->

#### 3.3.73 exMatMul {#3373-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


<!-- PDF p.149 -->

#### 3.3.74 exNorm {#3374-exnorm}



Applique la normalisation aux données d'entrée. Actuellement, il prend en charge LayerNormlization, RMSnormization et MeanVarianceNormalization:



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



Ici x est le vecteur d'entrée. μ et ε2 sont la moyenne et la variance du vecteur d'entrée:



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS est le carré moyen racine du vecteur d'entrée:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



La variation est la variance équivalente du vecteur d'entrée:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



ε est une petite valeur empêchant la division par zéro. W et B sont des paramètres optionnels.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- W(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- B(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- epsilon:float(par défaut 1e‐05)
  - valeur d'epsilon utilisée pour empêcher la division par 0.
- mode:chaîne
  - Prend en charge trois modes de normalisation sélectionnables : calque, rms et mean&#95;var.
- axes:int64&#91;&#93;(par défaut &#91;1&#93;)
  - Axes de normalisation : actuellement, seuls &#91;1&#93; et &#91;12,3&#93; sont pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.151 -->

#### 3.3.75 exSDPAttention {#3375-exsdpattention}



Calcule l'attention à l'échelle du produit point (SDPA) entre la requête, la clé et la valeur.



**Inputs**


- requête :T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- clé:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- valeur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- masque(facultatif):T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Broadcasting along any dimension is supported by default.
    - With FA enabled, only &#91;b,c,1,1&#93;,&#91;1,c,1,1&#93; and &#91;1,c,h,w&#93; are supported.
- Échelle(facultative):T3


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- FlashAttentionV2(FA): pris en charge.
  - Basé sur https://arxiv.org/abs/2307.08691. boucles internes dans le cache accélèrent l'exécution et réduisent l'utilisation de la bande passante, mais augmentent la taille du modèle; choisissez si activer selon le scénario et le modèle.
  - RKNPU pilote version&gt;=0.8.8
  - RKNPU Version de la bibliothèque d'exécution (librknnrt.so)&gt;=2.0.0
  - Type de données supporté:float16.


<!-- PDF p.152 -->

#### 3.3.76 exWindow {#3376-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.154 -->

### 3.4 RV1103/RV1106 {#34-rv1103rv1106}



<!-- PDF p.154 -->

#### 3.4.1 Ajouter {#341-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.154 -->

#### 3.4.2 AjouterRelu {#342-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.155 -->

#### 3.4.3 LotNormalisation {#343-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


<!-- PDF p.155 -->

#### 3.4.4 Concat {#344-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axeint64
  - axe


<!-- PDF p.156 -->

#### 3.4.5 Convolution {#345-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.157 -->

#### 3.4.6 Convolution de profondeur {#346-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.158 -->

#### 3.4.7 ConvolutionRelu {#347-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.158 -->

#### 3.4.8 Clip de convolution {#348-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.158 -->

#### 3.4.9 ConvolutionPRelu/LeakyRelu {#349-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.158 -->

#### 3.4.10 ConvolutionAjouter {#3410-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.158 -->

#### 3.4.11 ConvolutionSigmoïde {#3411-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.158 -->

#### 3.4.12 Convolutiontanh {#3412-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.13 ConvolutionSoftplus {#3413-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.14 ConvolutionHardSigmoïde {#3414-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.15 ConvolutionHardSwish {#3415-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.16 ConvolutionElu {#3416-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.17 ConvolutionSwish {#3417-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.18 ConvolutionMish {#3418-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.159 -->

#### 3.4.19 ConvolutionAddRelu {#3419-convolutionaddrelu}



Convolution fused, calcul d'ajout et de relu, Output=Relu(Add(Conv(Input0),Input1)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.160 -->

#### 3.4.20 Convulsions {#3420-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h=&#91;1,8&#93;
  - stride&#95;w -&#91;1,8&#93;
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.161 -->

#### 3.4.21 ConvTranposeRelu {#3421-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.161 -->

#### 3.4.22 Poignée de translation convexe {#3422-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.161 -->

#### 3.4.23 ConvTranposePRelu/LeakyRelu {#3423-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.161 -->

#### 3.4.24 Ajouter une solution de rechange {#3424-convtranposeadd}



ConvTranpose et ajouter le calcul, Output=Add(ConvTranpose(Input0),Input1).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.161 -->

#### 3.4.25 ConvTranposeSigmoïde {#3425-convtranposesigmoid}



Calcul de ConvTranpose et Sigmoïde, sortie = Sigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.26 ConvTranposeTanh {#3426-convtranposetanh}



Calcul de ConvTranpose et Tanh, sortie=Tanh(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.27 ConvTranposeSoftplus {#3427-convtranposesoftplus}



Calcul de ConvTranpose et Softplus, sortie=Softplus(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.28 ConvTranposeHardSigmoïde {#3428-convtranposehardsigmoid}



Calcul de ConvTranpose et HardSigmoïde, sortie=HardSigmoïde(ConvTranpose(Input)).



<!-- PDF p.162 -->

#### 3.4.29 ConvTranposeHardSwish {#3429-convtranposehardswish}



Calcul de ConvTranpose et HardSwish, sortie=HardSwish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.30 ConvranposeElu {#3430-convtranposeelu}



Calcul de ConvTranpose et d'Elu, sortie=Elu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.31 ConvTranposeSwish {#3431-convtranposeswish}



Calcul de ConvTranpose et Swish, sortie=Swish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.162 -->

#### 3.4.32 ConvTranposeMish {#3432-convtranposemish}



Calcul de ConvTranpose et de Mish, sortie=Mish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.163 -->

#### 3.4.33 Diviser {#3433-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.163 -->

#### 3.4.34 Élargir {#3434-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.164 -->

#### 3.4.35 Fûtmax {#3435-hardmax}



**Produits**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∗height∗width<=8192
```


- axe=1,hauteur*largeur&lt;16384, et hauteur*largeur égale 1 ou est supérieure à 8;
- 
- axe=3/‐1, canal * hauteur &lt; 16384, et canal * hauteur égale 1 ou est supérieure à 8; également soumis à des limites de transposition.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe durmax :1,3/‐1, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.165 -->

#### 3.4.36 LSTM {#3436-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initiale&#95;c:T3(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int32(Teneur)
- T3:int(Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.168 -->

#### 3.4.37 Max {#3437-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.169 -->

#### 3.4.38 Min {#3438-min}



Calcule le minimum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.169 -->

#### 3.4.39 Mul {#3439-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.170 -->

#### 3.4.40 MulRelu {#3440-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.170 -->

#### 3.4.41 Pad {#3441-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.171 -->

#### 3.4.42 MaxPool {#3442-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;
- stockage&#95;order:int64&#91;&#93;
  - Ordre de conservation préféré:0.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.172 -->

#### 3.4.43 GlobalMaxPool {#3443-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.173 -->

#### 3.4.44 Pois moyen {#3444-averagepool}



MediumPool consomme le tensor X d'entrée et applique le pooling moyen selon la taille du noyau, la taille de la couche et les longueurs du tampon. Il calcule en moyenne toutes les valeurs dans les sous-ensembles du tenseur d'entrée déterminé par le noyau et descend les échantillons en tensor Y de sortie pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.174 -->

#### 3.4.45 GlobalA moyennePool {#3445-globalaveragepool}



GlobalA moyennePool applique la mise en commun moyenne aux valeurs dans chaque canal de tensor d'entrée X. Ceci équivaut à la moyennePool avec kernel&#95;shape égal aux dimensions spatiales de la tensor d'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.175 -->

#### 3.4.46 Pow {#3446-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.176 -->

#### 3.4.47 Relu {#3447-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.176 -->

#### 3.4.48 Clip/ReLU6 {#3448-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.177 -->

#### 3.4.49 PRelu {#3449-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.178 -->

#### 3.4.50 FuiteRelu {#3450-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.178 -->

#### 3.4.51 Remodelage {#3451-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.179 -->

#### 3.4.52 Redimensionnement {#3452-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).



<!-- PDF p.180 -->

#### 3.4.53 Tranche {#3453-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.181 -->

#### 3.4.54 Softmax {#3454-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.181 -->

#### 3.4.55 exSoftmax13 {#3455-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.182 -->

#### 3.4.56 exSoftmaxMask {#3456-exsoftmaxmask}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.
- masque(facultatif):T1
  - forme:&#91;1,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.
- valeur de masque&#95;:int64
  - Valeurs nécessitant un masque :0,1.


<!-- PDF p.183 -->

#### 3.4.57 Séparer {#3457-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.183 -->

#### 3.4.58 Sous-section {#3458-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.184 -->

#### 3.4.59 Tile {#3459-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


<!-- PDF p.184 -->

#### 3.4.60 Transposition {#3460-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=8192,q=2048).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.187 -->

#### 3.4.61 Sigmoïde {#3461-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.187 -->

#### 3.4.62 Tanh {#3462-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.188 -->

#### 3.4.63 Plus doux {#3463-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.188 -->

#### 3.4.64 Sigmoïde dur {#3464-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.188 -->

#### 3.4.65 Swish dur {#3465-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.189 -->

#### 3.4.66 Élu {#3466-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.189 -->

#### 3.4.67 exSwish {#3467-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.190 -->

#### 3.4.68 exMish {#3468-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.190 -->

#### 3.4.69 exGelu {#3469-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


<!-- PDF p.191 -->

#### 3.4.70 où {#3470-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)


<!-- PDF p.192 -->

#### 3.4.71 exGlu {#3471-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


<!-- PDF p.192 -->

#### 3.4.72 exMatMul {#3472-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


<!-- PDF p.193 -->

#### 3.4.73 exSDPAttention {#3473-exsdpattention}



Calcule l'attention à l'échelle du produit point (SDPA) entre la requête, la clé et la valeur.



**Inputs**


- requête :T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- clé:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- valeur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- masque(facultatif):T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Broadcasting along any dimension is supported by default.
- Échelle(facultative):T3


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.194 -->

#### 3.4.74 exWindow {#3474-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.197 -->

### 3.5 RK3576/RV1126B {#35-rk3576rv1126b}



<!-- PDF p.197 -->

#### 3.5.1 Ajouter {#351-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.198 -->

#### 3.5.2 AjouterRelu {#352-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.198 -->

#### 3.5.3 LotNormalisation {#353-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.199 -->

#### 3.5.4 Concat {#354-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axeint64
  - axe


<!-- PDF p.199 -->

#### 3.5.5 Convolution {#355-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.200 -->

#### 3.5.6 Convolution de profondeur {#356-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.201 -->

#### 3.5.7 ConvolutionRelu {#357-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.202 -->

#### 3.5.8 Clip de convolution {#358-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.202 -->

#### 3.5.9 ConvolutionPRelu/LeakyRelu {#359-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.202 -->

#### 3.5.10 ConvolutionAjouter {#3510-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.202 -->

#### 3.5.11 ConvolutionSigmoïde {#3511-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.203 -->

#### 3.5.12 Convolutiontanh {#3512-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.203 -->

#### 3.5.13 ConvolutionSoftplus {#3513-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.203 -->

#### 3.5.14 ConvolutionHardSigmoïde {#3514-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.203 -->

#### 3.5.15 ConvolutionHardSwish {#3515-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.204 -->

#### 3.5.16 ConvolutionElu {#3516-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.204 -->

#### 3.5.17 ConvolutionSwish {#3517-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.204 -->

#### 3.5.18 ConvolutionMish {#3518-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.204 -->

#### 3.5.19 ConvolutionAddRelu {#3519-convolutionaddrelu}



Convolution fused, calcul d'ajout et de relu, Output=Relu(Add(Conv(Input0),Input1)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.205 -->

#### 3.5.20 Transmettre {#3520-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h=&#91;1,8&#93;
  - stride&#95;w -&#91;1,8&#93;
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.206 -->

#### 3.5.21 ConvTranposeRelu {#3521-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.206 -->

#### 3.5.22 Conv.TranposeClip {#3522-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.206 -->

#### 3.5.23 ConvTranposePRelu/LeakyRelu {#3523-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.206 -->

#### 3.5.24 Ajouter une solution de rechange {#3524-convtranposeadd}



ConvTranpose et ajouter le calcul, Output=Add(ConvTranpose(Input0),Input1).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.25 ConvTranposeSigmoïde {#3525-convtranposesigmoid}



Calcul de ConvTranpose et Sigmoïde, sortie = Sigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.26 ConvTranposeTanh {#3526-convtranposetanh}



Calcul de ConvTranpose et Tanh, sortie=Tanh(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.27 ConvTranposeSoftplus {#3527-convtranposesoftplus}



Calcul de ConvTranpose et Softplus, sortie=Softplus(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.28 ConvTranposeHardSigmoïde {#3528-convtranposehardsigmoid}



Calcul de ConvTranpose et HardSigmoïde, sortie=HardSigmoïde(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.29 ConvTranposeHardSwish {#3529-convtranposehardswish}



Calcul de ConvTranpose et HardSwish, sortie=HardSwish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.30 ConvranposeElu {#3530-convtranposeelu}



Calcul de ConvTranpose et d'Elu, sortie=Elu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.207 -->

#### 3.5.31 ConvTranposeSwish {#3531-convtranposeswish}



Calcul de ConvTranpose et Swish, sortie=Swish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.208 -->

#### 3.5.32 ConvTranposeMish {#3532-convtranposemish}



Calcul de ConvTranpose et de Mish, sortie=Mish(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.208 -->

#### 3.5.33 Diviser {#3533-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.209 -->

#### 3.5.34 Élargir {#3534-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.209 -->

#### 3.5.35 GRU {#3535-gru}



Unité de courant à glissière (GRU). Les extensions et variantes GRU sont nommées exGRU; les paramètres marqués (externes) sont exclusifs à exGRU. Les équations suivent:



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- linéaire&#95;avant&#95;reset:int
  - Sélectionne la variante LBR:1(T)ou0(F).
- direction(externe):chaîne
  - Spécifie la direction de traitement du GRU.
  - avant: processus GRU avant.
  - inverse: processus GRU en arrière.
  - bidirectionnel: traite le GRU dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée GRU; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - arrimée à l'intérieur de l'unité GRU; sans restriction, mais un alignement à 8 est recommandé.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.212 -->

#### 3.5.36 Rassemblement {#3536-gather}



Utilise des indices pour sélectionner les entrées de l'entrée X le long de l'axe spécifié et les concatener.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Indices:T2
  - Indices des éléments à rassembler; rang =1.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int(Teneur)


**Attributs**


- axe:int(Teneur)
  - axe
  - Spécifie la dimension d'entrée accessible par Indices.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.213 -->

#### 3.5.37 Fûtmax {#3537-hardmax}



Calcule l'activation hardmax pour l'entrée, après ONNX Hardmax‐13.



```text
Hardmax(input, axis) =
  1   if i = argmax(input, axis)
  0   otherwise
```



**Inputs**


- entrée:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;; quand axe=1, hauteur*largeur=&#91;1,16384);
    - When axis=3/‑1,channel∗height∈&#91;1,16384); also subject to tranpose limits.
    - 


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe durmax:axe{−1,3}, correspondant au canal et à la largeur.


<!-- PDF p.213 -->

#### 3.5.38 LSTM {#3538-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2,T3
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T4,T5(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initial&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int32(Teneur)
- T4: flocons (Écaliers)
- T5:int(Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.216 -->

#### 3.5.39 Max {#3539-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.217 -->

#### 3.5.40 Plus {#3540-greater}



Calcule plus pour les tenseurs d'entrée A et B.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.218 -->

#### 3.5.41 Min. {#3541-min}



Calcule le minimum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.219 -->

#### 3.5.42 Mul {#3542-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.219 -->

#### 3.5.43 MulRelu {#3543-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.


<!-- PDF p.220 -->

#### 3.5.44 Pad {#3544-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.221 -->

#### 3.5.45 MaxPool {#3545-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;
- stockage&#95;order:int64&#91;&#93;
  - Ordre de conservation préféré:0.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.222 -->

#### 3.5.46 GlobalMaxPool {#3546-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.223 -->

#### 3.5.47 MoyennePiscine {#3547-averagepool}



MediumPool consomme le tensor X d'entrée et applique le pooling moyen selon la taille du noyau, la taille de la couche et les longueurs du tampon. Il calcule en moyenne toutes les valeurs dans les sous-ensembles du tenseur d'entrée déterminé par le noyau et descend les échantillons en tensor Y de sortie pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.224 -->

#### 3.5.48 Pois moyen à l'échelle mondiale {#3548-globalaveragepool}



GlobalA moyennePool applique la mise en commun moyenne aux valeurs dans chaque canal de tensor d'entrée X. Ceci équivaut à la moyennePool avec kernel&#95;shape égal aux dimensions spatiales de la tensor d'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(1,7]
```


- 


```text
width∈(1,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.225 -->

#### 3.5.49 Pow {#3549-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.225 -->

#### 3.5.50 Relu {#3550-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.226 -->

#### 3.5.51 Clip/ReLU6 {#3551-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.226 -->

#### 3.5.52 Réplique {#3552-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.227 -->

#### 3.5.53 Fuite {#3553-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.228 -->

#### 3.5.54 Remodelage {#3554-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.228 -->

#### 3.5.55 Redimensionnement {#3555-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).


- Coopération multi-core: sans soutien.


<!-- PDF p.230 -->

#### 3.5.56 Tranche {#3556-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.230 -->

#### 3.5.57 Softmax {#3557-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.231 -->

#### 3.5.58 exSoftmax13 {#3558-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.232 -->

#### 3.5.59 exSoftmaxMask {#3559-exsoftmaxmask}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.
- masque(facultatif):T1
  - forme:&#91;1,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.
- valeur de masque&#95;:int64
  - Valeurs nécessitant un masque :0,1.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.233 -->

#### 3.5.60 Séparer {#3560-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.233 -->

#### 3.5.61 Sous-section {#3561-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2: flocons(constTensor)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.234 -->

#### 3.5.62 Tile {#3562-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.235 -->

#### 3.5.63 Transposition {#3563-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=268435456,q=65536).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.237 -->

#### 3.5.64 Sigmoïde {#3564-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.237 -->

#### 3.5.65 Tanh {#3565-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.238 -->

#### 3.5.66 Plus doux {#3566-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.238 -->

#### 3.5.67 Sigmoïde dur {#3567-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.239 -->

#### 3.5.68 Swish dur {#3568-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.239 -->

#### 3.5.69 Élu {#3569-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.240 -->

#### 3.5.70 exSwish {#3570-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.240 -->

#### 3.5.71 exMish {#3571-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.241 -->

#### 3.5.72 exGelu {#3572-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.241 -->

#### 3.5.73 où {#3573-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- Y&#95;tenseur:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Tensor), flocons16(Tensor)


<!-- PDF p.242 -->

#### 3.5.74 exGlu {#3574-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.243 -->

#### 3.5.75 exMatMul {#3575-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


**Autres appuis**


- Coopération multi-core: sans soutien.


<!-- PDF p.244 -->

#### 3.5.76 exNorm {#3576-exnorm}



Applique la normalisation aux données d'entrée. Actuellement, il prend en charge LayerNormlization, RMSnormization et MeanVarianceNormalization:



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



Ici x est le vecteur d'entrée. μ et ε2 sont la moyenne et la variance du vecteur d'entrée:



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS est le carré moyen racine du vecteur d'entrée:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



La variation est la variance équivalente du vecteur d'entrée:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



ε est une petite valeur empêchant la division par zéro. W et B sont des paramètres optionnels.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- W(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
- B(facultatif):T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- epsilon:float(par défaut 1e‐05)
  - valeur d'epsilon utilisée pour empêcher la division par 0.
- mode:chaîne
  - Prend en charge trois modes de normalisation sélectionnables : calque, rms et mean&#95;var.
- axes:int64&#91;&#93;(par défaut &#91;1&#93;)
  - Axes de normalisation : actuellement, seuls &#91;1&#93; et &#91;12,3&#93; sont pris en charge.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.245 -->

#### 3.5.77 exSDPAttention {#3577-exsdpattention}



Calcule l'attention à l'échelle du produit point (SDPA) entre la requête, la clé et la valeur.



**Inputs**


- requête :T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- clé:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- valeur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- masque(facultatif):T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Broadcasting along any dimension is supported by default.
    - With FA enabled, only &#91;b,c,1,1&#93;,&#91;1,c,1,1&#93; and &#91;1,c,h,w&#93; are supported.
- Échelle(facultative):T3


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: supporté sur RK3576 / non supporté sur RV1126B.
- FlashAttentionV2(FA): pris en charge.
  - Basé sur https://arxiv.org/abs/2307.08691. boucles internes dans le cache accélèrent l'exécution et réduisent l'utilisation de la bande passante, mais augmentent la taille du modèle; choisissez si activer selon le scénario et le modèle.
  - Version du pilote RKNPU&gt;=0.9.7
  - RKNPU Version de la bibliothèque d'exécution (librknnrt.so)&gt;=2.1.0
  - Type de données supporté:float16.


<!-- PDF p.246 -->

#### 3.5.78 exWindow {#3578-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.249 -->

### 3.6 RK2118 {#36-rk2118}



<!-- PDF p.249 -->

#### 3.6.1 Ajouter {#361-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.249 -->

#### 3.6.2 AjouterRelu {#362-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


<!-- PDF p.250 -->

#### 3.6.3 LotNormalisation {#363-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


<!-- PDF p.250 -->

#### 3.6.4 Concat {#364-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:Float16(Teneur)


**Attributs**


- axeint64
  - axe


<!-- PDF p.251 -->

#### 3.6.5 Convolution {#365-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.252 -->

#### 3.6.6 Convolution de profondeur {#366-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.253 -->

#### 3.6.7 ConvolutionRelu {#367-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.253 -->

#### 3.6.8 Clip de convolution {#368-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.253 -->

#### 3.6.9 ConvolutionPRelu/LeakyRelu {#369-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.253 -->

#### 3.6.10 ConvolutionAjouter {#3610-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.253 -->

#### 3.6.11 ConvolutionSigmoïde {#3611-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.253 -->

#### 3.6.12 ConvolutionTanh {#3612-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.13 ConvolutionSoftplus {#3613-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.14 ConvolutionHardSigmoïde {#3614-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.15 ConvolutionHardSwish {#3615-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.16 ConvolutionElu {#3616-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.17 ConvolutionSwish {#3617-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.254 -->

#### 3.6.18 ConvolutionMish {#3618-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.255 -->

#### 3.6.19 Convulsions {#3619-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h=&#91;1,8&#93;
  - stride&#95;w -&#91;1,8&#93;
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.256 -->

#### 3.6.20 Diviser {#3620-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.257 -->

#### 3.6.21 Élargir {#3621-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.257 -->

#### 3.6.22 LSTM {#3622-lstm}



Mémoire à court terme (LSTM). Les extensions et variantes LSTM sont nommées exLSTM; les paramètres marqués (externe) sont exclusifs à exLSTM. Les équations suivent:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**Inputs**


- X:T1
  - forme:&#91;seq&#95;longueur,batch&#95;size,input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- batchsize -(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
inputsize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- W:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,input&#95;dimension&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- R:T1
  - forme:&#91;num&#95;directions,4&#42;hidden&#95;dimension,hidden&#95;dimension&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- B:T2
  - forme:&#91;num&#95;directions,8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1ou2
- Appui à la quantification
  - par couche
  - par canal
- séquence&#95;lens:T3(facultatif)
  - forme:&#91;batch&#95;size&#93;; batchsize="(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiplex de 4.
    - 
- initial&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- initial&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Produits**


- Y:T1
  - forme:&#91;seq&#95;longueur,num&#95;directions,batch&#95;size,hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; batchsize .(0,8192&#93;; les valeurs supérieures à 1 doivent être des multiples de 4.
- 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;h:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche
- Y&#95;c:T1(facultatif)
  - forme:&#91;num&#95; directions,batch&#95;size,hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- Appui à la quantification
  - par couche


**Attributs**


- direction(externe):chaîne
  - Spécifie la direction de traitement LSTM.
  - avant : traite les processus LSTM avant.
  - inversement : traite LSTM en arrière.
  - bidirectionnel : traite LSTM dans les deux sens.
- séquence&#95;size(extern):int
  - Spécifie les suivantes de l'entrée LSTM; sans restriction, mais l'alignement à 4 est recommandé.
- ideal&#95;size(extern):int
  - taille cachée dans l'unité LSTM; sans restriction, mais l'alignement à 8 est recommandé.
- proj&#95;size(extern):int
  - proj&#95;size pour la projection; projsize=&#91;0,hiddensize&#93;.
  - Actuellement limité à 0; la projection n'est pas encore prise en charge.
- Enter&#95;forget(extern):int
  - Sélectionne la variante cifg:1(T)or0(F). Actuellement limitée à 0, donc elle n'est pas encore prise en charge.
- hash&#95;projection(extern):int
  - variante de projection:1(T)or0(F). Actuellement limité à 0, il n'est donc pas encore supporté.
- entrée&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme d'entrée correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, sequence&#95;size et cachette&#95;size de cette op doivent être fournies.
  - snc: la forme d'entrée pour cette mise en page est &#91;seqs,batches,input&#95;size&#93;.
  - (sn)c : la forme d'entrée pour cette mise en page est &#91;seqs&#42;batches,input&#95;size,1,1&#93;.
- sortie&#95;layout(externe):int
  - Spécifie une mise en page compatible avec la signification de la forme de sortie correspondante.
  - La disposition spécifiée et la taille réelle de batch&#95;, séquence&#95;size, cached&#95;size et les directions de cette op doivent être fournies.
  - sbnc: la forme de sortie pour cette mise en page est &#91;seqs, directions, blocs,hidden&#95;size&#93;.
  - (sn)c : la forme de sortie pour cette mise en page est &#91;seqsbatches, directionsinput&#95;size,1,1&#93;.


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.260 -->

#### 3.6.23 Max {#3623-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.261 -->

#### 3.6.24 Mul {#3624-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.262 -->

#### 3.6.25 MulRelu {#3625-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.262 -->

#### 3.6.26 Plaquette {#3626-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.263 -->

#### 3.6.27 MaxPool {#3627-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
  - Note : kernel&#95;h=1 et kernel&#95;w=1 ensemble ne sont pas pris en charge.
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.264 -->

#### 3.6.28 GlobalMaxPool {#3628-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=1(0,7&#93;). Remarque : kernel&#95;h=1 et kernel&#95;w=1 ensemble ne sont pas pris en charge.
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.265 -->

#### 3.6.29 Pois moyen {#3629-averagepool}


- Non supporté (converti par l'outil en convolution).


<!-- PDF p.265 -->

#### 3.6.30 Pois moyen à l'échelle mondiale {#3630-globalaveragepool}


- Non supporté (converti par l'outil en convolution).


<!-- PDF p.265 -->

#### 3.6.31 Pow {#3631-pow}



```text
Z =XY
```



Exponentiation: prend des données d'entrée (un tensor) et un exposant, et produit des données de sortie (un tensor).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- Y:T2
  - forme:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**Produits**


- Z:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:int8(Tensor),int32(Tensor),int64(Tensor),float16(Tensor),float(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.266 -->

#### 3.6.32 Relu {#3632-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.266 -->

#### 3.6.33 Clip/ReLU6 {#3633-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.267 -->

#### 3.6.34 PRelu {#3634-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.267 -->

#### 3.6.35 Fuite {#3635-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.268 -->

#### 3.6.36 Remodelage {#3636-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.268 -->

#### 3.6.37 Redimensionnement {#3637-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).



<!-- PDF p.270 -->

#### 3.6.38 Tranche {#3638-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:Float16(Teneur)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.270 -->

#### 3.6.39 Softmax {#3639-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



Également soumis à des limites de spécification transposables.



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.271 -->

#### 3.6.40 exSoftmax13 {#3640-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 
- largeur:· axe=1, libre;


```text
· axis=3/‑1,width∈(0,8192]
```



Également soumis à des limites de spécification transposables.



**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.272 -->

#### 3.6.41 exSoftmaxMask {#3641-exsoftmaxmask}


- Pas encore soutenu.


<!-- PDF p.272 -->

#### 3.6.42 Séparer {#3642-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:Float16(Teneur)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.272 -->

#### 3.6.43 Sous-section {#3643-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.273 -->

#### 3.6.44 Tile {#3644-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


<!-- PDF p.274 -->

#### 3.6.45 Transposition {#3645-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=268435456,q=65536).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int16(Tensor), flocons16(Tensor)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.276 -->

#### 3.6.46 Sigmoïde {#3646-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.276 -->

#### 3.6.47 Tanh {#3647-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.276 -->

#### 3.6.48 Plus doux {#3648-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.277 -->

#### 3.6.49 Sigmoïde dur {#3649-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=0.5
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.277 -->

#### 3.6.50 Paille {#3650-hardswish}



Applique l'élément durSwish dans le sens: y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,beta=0,5.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.278 -->

#### 3.6.51 Élu {#3651-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.278 -->

#### 3.6.52 exSwish {#3652-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.278 -->

#### 3.6.53 exMish {#3653-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.279 -->

#### 3.6.54 exGelu {#3654-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)


<!-- PDF p.279 -->

#### 3.6.55 Dans {#3655-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:float16(Teneur)


<!-- PDF p.280 -->

#### 3.6.56 exConvStreaming {#3656-exconvstreaming}



Pour réduire la latence des modèles de parole, l'entrée de convolution originale est divisée en segments d'une durée. Chaque segment est associé séparément et les résultats sont mis en cache pour les périodes subséquentes, permettant le traitement audio en streaming.



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: currently width=1 is supported.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.281 -->

#### 3.6.57 exConvStreamingPRelu/LeakyRelu {#3657-exconvstreamingpreluleakyrelu}



Calculs de exConvStreaming et de PRelu/LeakyRelu, sortie = PRelu(exConvStreaming(Input)) ou



```text
Output=
```



LeakyRelu(exConvStreaming(Input))



La description et les limites sont les mêmes que exConvStreaming.



<!-- PDF p.282 -->

#### 3.6.58 exGlu {#3658-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


<!-- PDF p.282 -->

#### 3.6.59 exMatMul {#3659-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


<!-- PDF p.283 -->

#### 3.6.60 exWindow {#3660-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:float16(Teneur)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.286 -->

### 3.7 RV1103B/RV1106B {#37-rv1103brv1106b}



<!-- PDF p.286 -->

#### 3.7.1 Ajouter {#371-add}



Effectue l'ajout binaire élément par élément (C=A+B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.286 -->

#### 3.7.2 AjouterRelu {#372-addrelu}



Calcul d'ajout et de relu, C=Relu(A+B).



**Inputs**


- Comme Add.


**Produits**


- Comme Add.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.287 -->

#### 3.7.3 Normalisation par lots {#373-batchnormalization}



Applique la normalisation par lots au tenseur d'entrée tel que décrit dans https://arxiv.org/abs/1502.03167.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- epsilon:float (par défaut=1e‐5)
  - Valeur ajoutée réelle lors de la division par l'écart type pour éviter la division par 0.
  - epsilon-.(0,0)&#93;
- dynamique: flood
  - Paramètre moyen mobile utilisé pendant l'entraînement.


<!-- PDF p.287 -->

#### 3.7.4 Concat {#374-concat}



Concaténer une séquence de vecteurs le long de l'axe en un seul vecteur. Toutes les dimensions vectorielles autres que l'axe doivent correspondre.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Teneur)


**Attributs**


- axeint64
  - axe


<!-- PDF p.288 -->

#### 3.7.5 Convolution {#375-convolution}



Convolution



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h-&#91;1,31&#93;
  - dilatations&#95;w=&#91;1,31&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.289 -->

#### 3.7.6 Convolution de profondeur {#376-depthwiseconvolution}



Convolution séparable dans le sens de la profondeur



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - Appui à la quantification
    - per‑layer
- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h-&#91;1,7&#93;
  - stride&#95;w=&#91;1,7&#93;
- les tampons:int(pads&#95;top,pads&#95;left,pads&#95;bottom,pads&#95;right)
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.290 -->

#### 3.7.7 ConvolutionRelu {#377-convolutionrelu}



Calcul de convolution et de relu, sortie=relu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.290 -->

#### 3.7.8 Clip de convolution {#378-convolutionclip}



Calcul de convolution et de clips, sortie=clip(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.290 -->

#### 3.7.9 ConvolutionPRelu/LeakyRelu {#379-convolutionpreluleakyrelu}



Calcul de la convolution et du reliure/leakyRelu, sortie = reliure(conv(input)) ou sortie =



LeakyRelu(Conv(Input))



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.290 -->

#### 3.7.10 ConvolutionAjouter {#3710-convolutionadd}



Convolution et ajout de calcul, sortie=Add(Conv(Input0), Input1).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.290 -->

#### 3.7.11 ConvolutionSigmoïde {#3711-convolutionsigmoid}



Calcul de convolution et de sigmoïde, sortie = sigmoïde (conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.290 -->

#### 3.7.12 Convolutiontanh {#3712-convolutiontanh}



Calcul de Convolution et Tanh, sortie=Tanh(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.13 ConvolutionSoftplus {#3713-convolutionsoftplus}



Calcul de convolution et de Softplus, sortie=Softplus(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.14 ConvolutionHardSigmoïde {#3714-convolutionhardsigmoid}



Convolution et calcul hardSigmoïde, sortie = HardSigmoïde(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.15 ConvolutionHardSwish {#3715-convolutionhardswish}



Convolution et calcul hardSwish, sortie=HardSwish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.16 ConvolutionElu {#3716-convolutionelu}



Calcul de convolution et d'élus, sortie=elu(conv(input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.17 ConvolutionSwish {#3717-convolutionswish}



Calcul de la convolution et de la swish, sortie=swish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.291 -->

#### 3.7.18 ConvolutionMish {#3718-convolutionmish}



Calcul de Convolution et de Mish, sortie=Mish(Conv(Input)).



Les limites de description et de spécification sont les mêmes que celles de Convolution.



<!-- PDF p.292 -->

#### 3.7.19 Convulsions {#3719-convtranspose}



Convolution transposée



**Inputs**


- Input&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


largeur est limitée; voir les instructions d'entrée de modèle.



```text
- **量化支持**
  - per-layer
```


- Poids:T1
  - forme:&#91;output&#95;channel,input&#95;channel,kernel&#95;h,kernel&#95;w&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- Appui à la quantification
  - par couche
  - par canal


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Attributs**


- Les étapes:int(strides&#95;h,strides&#95;w)
  - stride&#95;h=&#91;1,8&#93;
  - stride&#95;w -&#91;1,8&#93;
- les tampons:int(les tampons) &#95; haut, les pavés &#95; gauche, les pavés &#95; fond, pads &#95; (à droite). Lors du réglage du pad, notez que les éléments suivants ne sont pas pris en charge : noyau &#95;h&#42; dilatations &#95; h-dilations &#95; Châssis &#95; haut &lt; 0; amande &#95;w&#42; dilatations &#95; Les indicateurs de l'état de santé &#95; w-pads &#95; gauche &lt; 0; marche &#95;h&#42; (hauteur‐1)-pattes &#95; haut+1 &lt; sortie &#95; h; marche &#95;w&#42; (largeur‐1)-pads &#95; gauche+1 &lt; sortie &#95;w.
  - les tampons&#95;top ,&#91;0,15&#93;
  - les tampons&#95;left=&#91;0,15&#93;
  - les tampons&#95;bottom ,&#91;0,15&#93;
  - les tampons&#95;right ,&#91;0,15&#93;
- Groupe:int
  - group: seulement 1 est supporté; num&#95;output est supporté si et seulement si num&#95;input=num&#95;output.
- dilatations:int(dilatations&#95;h,dilatations&#95;w)
  - dilatations&#95;h=&#91;1,32&#93;
  - dilatations&#95;w ,&#91;1,32&#93;
  - Lorsque la dilatation diffère de (1,1), seul le noyau=(1,1) est pris en charge.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.293 -->

#### 3.7.20 ConvTranposeRelu {#3720-convtranposerelu}



Calcul de ConvTranpose et Relu, Output=Relu(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.293 -->

#### 3.7.21 Poignée convante {#3721-convtranposeclip}



Calcul de ConvTranpose et Clip, sortie=Clip(ConvTranpose(Input)).



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.293 -->

#### 3.7.22 ConvTranposePRelu/LeakyRelu {#3722-convtranposepreluleakyrelu}



Calcul de ConvTranpose et de PRelu/LeakyRelu, sortie=PRelu(ConvTranpose(Input)) ou sortie=



LeakyRelu(ConvTranpose(Input))



Les limites de description et de spécification sont les mêmes que ConvTranspose.



<!-- PDF p.293 -->

#### 3.7.23 Diviser {#3723-div}



Effectue la division binaire par éléments (C=A/B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:float16(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.294 -->

#### 3.7.24 Élargir {#3724-expand}



Diffuse le tenseur d'entrée en utilisant les règles de forme et de diffusion données, semblables à numpy.array(input) &#42;numpy.ones(shape): les dimensions sont alignées sur la droite; chaque paire de dimensions correspondantes doit être égale ou l'une d'entre elles doit être 1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- forme:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int64(Teneur)


Contraintes en matière de radiodiffusion


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.295 -->

#### 3.7.25 Max {#3725-max}



Calcule le maximum des tenseurs d'entrée par élément.



**Inputs**


- A:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.295 -->

#### 3.7.26 Mul {#3726-mul}



Effectue la multiplication binaire par éléments (C=A&#42;B), supportant la diffusion multidirectionnelle de style NumPy.



**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.296 -->

#### 3.7.27 MulRelu {#3727-mulrelu}



Calcul de Mul et Relu, C=Relu(A&#42;B).



**Inputs**


- Comme Mul.


**Produits**


- Comme Mul.


**Autres appuis**


- Coopération multi-cores: soutenue.


<!-- PDF p.296 -->

#### 3.7.28 Pad {#3728-pad}



Avec un tenseur de données (données), un tenseur de valeurs de rembourrage de début/fin pour chaque axe (pads), un mode (mode) et une valeur constante (constante&#95;value), produit un tenseur ajouté (output).



**Inputs**


- données:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- les coussinets:T2
  - forme : &#91;batch&#95;à partir du canal&#95;à partir du début, hauteur&#95;à partir du début, largeur&#95;à partir du début, lot&#95;à partir du fin,chan‐nel&#95;à partir dufin,hauteur&#95;à partir dufin,longueur&#95;à partir dufin&#93;
- constante&#95;valeur(facultative):T3
  - forme:&#91;1&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int64(Teneur)
- T3:float(Scalar),int8(Scalar),float16(Scalar)


**Attributs**


- mode:string (constante par défaut)
  - Modes supportés: constant, réfléchi.
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.297 -->

#### 3.7.29 Pois max {#3729-maxpool}



MaxPool consomme tensor X d'entrée et applique le pooling max selon la taille du noyau, la taille des brins et les longueurs des coussinets. Il calcule le maximum sur les sous-ensembles du tenseur d'entrée déterminé par le noyau, en diminuant l'échantillonnage en tenseur de sortie Y pour un traitement ultérieur. La forme spatiale de sortie dépend de l'utilisation d'un rembourrage explicite (pads) ou automatique (auto&#95;pad). Seul le rembourrage explicite est utilisé ici.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.298 -->

#### 3.7.30 GlobalMaxPool {#3730-globalmaxpool}



GlobalMaxPool prend tensor X d'entrée et applique la mise en commun maximale aux valeurs de chaque canal. Il est équivalent à MaxPool avec kernel&#95;shape égal aux dimensions spatiales de l'entrée.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Attributs**


- kernel&#95;shape:int64(kernel&#95;h,kernel&#95;w)
  - noyau &#95;h∈(0,7&#93;
  - kernel&#95;w=0.7&#93;
- auto&#95;pad:chaîne
  - Mode de padding : seul NOTSET est pris en charge.
- Ceil&#95;mode:int64
  - Forme de sortie informatique avec ceil ou plancher: non supporté.
- Les étapes:int64(strides&#95;h,strides&#95;w)
  - les pas en avant &#95;h∈(0,8&#93;
  - strudes&#95;w--(0,8&#93;
- count&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad, qu'il s'agisse d'inclure des valeurs de pad dans le calcul:1.
- Pad:int64(pad&#95;top,pad&#95;left,pad&#95;bottom,pad&#95;right)
  - Pad&#95;top ,&#91;0,7&#93;
  - tampon &#95; gauche &#91;0,7&#93;
  - board&#95;bottom ,&#91;0,7&#93;
  - tampon &#95; droite &#91;0,7&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:Flotte (Écalier)


<!-- PDF p.299 -->

#### 3.7.31 Pois moyen {#3731-averagepool}


- Non supporté (converti par l'outil en convolution).


<!-- PDF p.299 -->

#### 3.7.32 Pois moyen mondial {#3732-globalaveragepool}


- Non supporté (converti par l'outil en convolution).


<!-- PDF p.299 -->

#### 3.7.33 Relu {#3733-relu}



Définit les valeurs négatives de la force d'entrée à zéro; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.300 -->

#### 3.7.34 Clip/ReLU6 {#3734-cliprelu6}



Les valeurs de tension d'entrée des clips sont &#91;0,6&#93;.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.301 -->

#### 3.7.35 Rép. {#3735-prelu}



Échelle les valeurs négatives de force d'entrée par un paramètre apprenant; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer/per‑channel


**Attributs**


- pente: coefficient de PRelu.
  - Seul un scalaire ou des coefficients le long de la dimension C sont pris en charge.


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.301 -->

#### 3.7.36 FuiteRelu {#3736-leakyrelu}



Échelle les valeurs de force d'entrée négatives par un rapport fixe; les valeurs positives demeurent inchangées.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - None


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.302 -->

#### 3.7.37 Remodelage {#3737-reshape}



Renvoie un tenseur de la forme spécifiée sans changer les données d'entrée ou le nombre d'éléments.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- forme:int
  - Spécifie la forme de tenseur de sortie.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.


<!-- PDF p.302 -->

#### 3.7.38 Redimensionnement {#3738-resize}



Redimensionne le tenseur d'entrée. En général, chaque valeur de sortie est calculée comme une moyenne pondérée d'un quartier (emplacements d'échantillonnage) dans le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- (facultatif):T2
  - Pas encore pris en charge.
- échelles (facultative):T2
  - Tableau des facteurs d'échelle dans chaque dimension.
- tailles(facultatif):T3
  - Taille cible du tenseur de sortie.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)
- T3:int64(Teneur)


**Attributs**


- antialias:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- axes:int&#91;&#93;
  - La configuration de ce système n'est actuellement pas prise en charge.
- coordonnées&#95;transformation&#95;mode:chaînes (par défaut -moitié&#95;pixel)
  - Actuellement, il ne prend en charge que half&#95;pixel, pytorch&#95;half&#95;pixel et alignez&#95;corners.
- cubic&#95;coeff&#95;a:float (par défaut ‐0,75)
  - La configuration de ce système n'est actuellement pas prise en charge.
- exclure&#95; hors-side:int (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- extrapolation&#95;valeur:float (par défaut 0)
  - La configuration de ce système n'est actuellement pas prise en charge.
- keep&#95;aspect&#95;ratio&#95;policy:strings (default -Stretch)
  - La configuration de ce système n'est actuellement pas prise en charge.
- mode:chaînes (par défaut -nearest)
  - Seuls les plus proches et linéaires sont actuellement configurables.
- le plus proche&#95;mode:chaînes (par défaut -round&#95;prefer&#95;floor)
  - La configuration de ce système n'est actuellement pas prise en charge.


Support : actuellement, seule l'échelle entière en largeur et en hauteur est prise en charge, avec des facteurs entiers 2‐8. Une entrée (1,c,1,1) peut être agrandie à (1,c,h,w).



<!-- PDF p.304 -->

#### 3.7.39 Tranche {#3739-slice}



Obtient une tranche du vecteur actuel en utilisant les mêmes règles que NumPy sliceing.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Teneur)


**Attributs**


- commence:int(Teneur)
  - Position de départ des tranches: libre.
- fin:int(Teneur)
  - Position de l'extrémité de la tranche: libre.
- axes:int(Teneur)
  - Sélection de l'axe des tranches : n'importe quel axe 0~3; plusieurs axes peuvent être sélectionnés simultanément.
- étapes:int(Teneur)
  - Sélectionne l'étape le long de chaque axe tranché.
  - Lorsque la hauteur &#42; largeur==1 &amp;&amp; canal%subc==0 &amp;&amp; commence &#91;1&#93; %subc==0 &amp;&amp; fin &#91;1&#93; %subc==0 &amp;&amp; étapes &#91;1&#93;&lt; = subc, les étapes peuvent différer de 1. Sinon, SliceOP ne fonctionne sur le NPU que lorsque les étapes sont franchies. &#91;1,1,1,1&#93;.


<!-- PDF p.304 -->

#### 3.7.40 Softmax {#3740-softmax}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.305 -->

#### 3.7.41 exSoftmax13 {#3741-exsoftmax13}



Cet opérateur calcule les valeurs exponentielles normalisées de l'entrée:



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



L'attribut -Axis-- spécifie la dimension dans laquelle Softmax est appliqué. Le tenseur de sortie a la même forme et contient les valeurs Softmax d'entrée correspondantes.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;, sous réserve des limites de spécification transposent.


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- axe:int64
  - axe de la softmax :1,3, correspondant au canal et à la largeur.


<!-- PDF p.305 -->

#### 3.7.42 exSoftmaxMask {#3742-exsoftmaxmask}


- Pas encore soutenu.


<!-- PDF p.306 -->

#### 3.7.43 Séparer {#3743-split}



Divise le vecteur le long de l'axe en vecteurs num&#95;outputs; la division spécifie leurs dimensions le long de l'axe.



**Inputs**


- Input&#95;tenseur:T
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie :T
  - Un ou plusieurs vecteurs de sortie, déterminés par num&#95;outputs.
  - forme: déterminée par la scission.
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T:int8(Teneur)


**Attributs**


- axe:int
  - axe
- num&#95;outputs:int
- Fendue:int(Teneur)


<!-- PDF p.306 -->

#### 3.7.44 Sous-section {#3744-sub}


- Effectue la soustraction binaire par élément (C=A‐B), supportant la diffusion multidirectionnelle de style NumPy.


**Inputs**


- A:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**Produits**


- C:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2: flocons(constTensor)


<!-- PDF p.307 -->

#### 3.7.45 Carreaux {#3745-tile}



Construit un tenseur en diluant le tenseur donné, comme le carrelage NumPy mais sans radiodiffusion.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
- répéter:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Tensor), flocons16(Tensor)
- T2:int64(Teneur)


<!-- PDF p.307 -->

#### 3.7.46 Transposition {#3746-transpose}



Transpose le tenseur d'entrée.



**Inputs**


- X:T1
  - forme:&#91;n1,c1,h1,w1&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Produits**


- Y:T1,T2
  - forme:&#91;n2,c2,h2,w2&#93;
    - See the attribute list for detailed constraints.
  - Appui à la quantification
    - per‑layer


**Attributs**


- perm, ordre des axes transposés: les contraintes pour chaque perm suivent (p=268435456,q=65536).
  - perm=&#91;0,12,3&#93;
    - Unrestricted
  - perm=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;0,2,3,1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - perm=&#91;0,2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0,3,1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - perm=&#91;0,3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - perm=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - perm=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - perm=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - perm=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - perm=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - perm=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - perm=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - perm=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - perm=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - perm=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3,0,1,1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - perm=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - perm=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - perm=&#91;3,1,0,2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - perm=&#91;3,1,2,0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:int16(Teneur)


**Autres appuis**


- Coopération multi-cœurs: pas actuellement soutenue.


<!-- PDF p.310 -->

#### 3.7.47 Sigmoïde {#3747-sigmoid}



Appliquer y=1/(1+exp(‐x)) au tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.310 -->

#### 3.7.48 Tanh {#3748-tanh}



Calcule la tangente hyperbolique de chaque élément de tension d'entrée.



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.311 -->

#### 3.7.49 Plus doux {#3749-softplus}



Applique Softplus en termes d'élément, y=ln(exp(x)+1).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.311 -->

#### 3.7.50 Sigmoïde dur {#3750-hardsigmoid}



Applique y=max(0,min(1,alpha&#42;x+beta)) dans le sens de l'élément du tenseur d'entrée pour produire le tenseur de sortie, où



```text
alpha=1/6，beta=
```


- (0) 5


**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.312 -->

#### 3.7.51 Swish dur {#3751-hardswish}



S'applique à l'élément durSwish, y = x &#42; max(0, min(1, alpha &#42; x + bêta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), où alpha=1/6,



```text
beta=0.5
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.312 -->

#### 3.7.52 Élu {#3752-elu}



Applique f(x)=alpha&#42;(exp(x)‐1.)forx&lt;0,f(x)=xforx&gt;=0 élément par élément pour produire le tenseur de sortie, avec alpha=1.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.313 -->

#### 3.7.53 exSwish {#3753-exswish}



Applique l'élément Sigmoïde linéaire Unit. Swish est également appelé SiLU: y=x&#42;sigmoid(x).



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.313 -->

#### 3.7.54 exMish {#3754-exmish}



Appliquer mish(x)=x&#42;tanh(softplus(x))=x&#42;tanh(ln(1+e^{x}) en sens de l'élément dans le tenseur d'entrée pour produire le tenseur de sortie.



**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.313 -->

#### 3.7.55 exGelu {#3755-exgelu}



Appliquer y =x∗Φ(x) en sens des éléments au tenseur d'entrée pour produire le tenseur de sortie. Lorsque Φ(x) est réglé à than,



```text
$y=
```


- (1) 5&#42;x&#42;(1+Tanh(\sqrt{\frac{2}{\pi}} &#42;(x+0.044715&#42;x^3))$


**Inputs**


- entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


**Produits**


- sortie:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)


<!-- PDF p.314 -->

#### 3.7.56 Dans {#3756-where}



Sélectionne les valeurs de x&#95;tensor ou y&#95;tensor selon mask&#95;tensor : True sélectionne la valeur correspondante x&#95;tensor; sinon la valeur y&#95;tensor.



**Inputs**


- masque&#95;tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- x&#95;tenseur:&#42;T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.
- y&#95; tenseur:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
  - Contraintes en matière de radiodiffusion
    - Broadcasting constraints are the same as for Expand.


**Produits**


- sortie:T2
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:bool(Teneur)
- T2:int8(Teneur)


<!-- PDF p.315 -->

#### 3.7.57 exGlu {#3757-exglu}



Fonction de l'unité linéaire graduée; a est la première moitié de la matrice d'entrée et b est la deuxième moitié.



```text
GLU(a,b)=a⊗σ(b)
```



**Inputs**


- Entrée:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;
  - Support de quantification:par couche.


**Produits**


- Produit:T1
  - forme:&#91;batch,canal/2,hauteur,largeur&#93;
  - Support de quantification:par couche.


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- axe:int(default=1)
  - Dimension sur laquelle diviser l'entrée.
  - Contrainte : 1 seul est pris en charge.


<!-- PDF p.315 -->

#### 3.7.58 exMatMul {#3758-exmatmul}



Multiplication des matrices



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**Inputs**


- A:T1
  - forme:&#91;b,k,1,n&#93;
    - k ∈(0,8192&#93;
  - Appui à la quantification
    - per‑layer
- B:T1
  - forme:&#91;b,k,1,m&#93;
  - Appui à la quantification
    - per‑layer
- C(facultatif):T1,T2
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer
  - Appui à la radiodiffusion
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**Produits**


- Y:T1
  - forme:&#91;b,n,1,m&#93;
  - Appui à la quantification
    - per‑layer


** Contraintes liées au type de données**


- T1:int8(Teneur)
- T2:flux(Teneur)


**Attributs**


- c&#95;type:strings(default -add-)
  - Sélectionnez ajouter ou bul pour préciser si C est ajouté ou multiplié.


<!-- PDF p.316 -->

#### 3.7.59 exWindow {#3759-exwindow}



exWindow dérive de window&#95; partition et window&#95;reverse dans swin&#95;transformer. Dans le papier d'origine, les fonctionnalités d'entrée sont divisées en fenêtres non-overlaping de window&#95;size×window&#95;size. Les caractéristiques d'entrée et de sortie doivent avoir une forme 4 dimensions, cloisonnée en hauteur et en largeur. La mise en œuvre de PyTorch est la suivante :



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**Inputs**


- X:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


**Produits**


- Y:T1
  - forme:&#91;batch,canal,hauteur,largeur&#93;


** Contraintes liées au type de données**


- T1:int8(Teneur)


**Attributs**


- mode:chaîne
  - Modes pris en charge: partition,inverse, partition&#95;num&#95;first.
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints
  - Vecteur 2 dimensions des tailles de fenêtre, définissant la hauteur et la largeur de chaque fenêtre. Le calcul de l'attention et l'extraction des fonctionnalités dans chaque fenêtre utilisent cette taille.
- num&#95;fenêtres:listedesincorporations
  - Vecteur 2 dimensions du nombre de fenêtres, définissant le nombre de fenêtres en lesquelles la hauteur et la largeur des éléments d'entrée sont divisées.


**Autres appuis**


- Coopération multi-cœurs: pas encore soutenue.
- 3566/3568 Spécifications de l'opérateur
- 3588 spécifications de l'opérateur
- 3562 spécifications de l'opérateur
- 1103/1106 spécifications de l'opérateur
- 3576/RV1126B spécifications de l'opérateur
- 2118 spécifications de l'opérateur
- 1103B/1106B spécifications de l'opérateur


<!-- PDF p.319 -->

## Spécifications de l'opérateur du processeur {#cpu-operator-specifications}



<!-- PDF p.319 -->

### 4.1 Remarque: {#41-note}


- RK2118 ne supporte aucun des opérateurs du CPU.
- RV1106/RV1103/RV1106B/RV1103B ne prend en charge que certains des opérateurs CPU énumérés ci-dessous.
  - Concat, DataConvert, Div, exLayerNorm, Exp, Rassembler, ReduceL2, ReduceMax, Reformpe,ScatterND,Softmax


<!-- PDF p.319 -->

### 4.2 Ajouter {#42-add}


- Exposé succinct: ajout.
- Contraintes : sans restriction.


<!-- PDF p.319 -->

### 4.3 Pois moyen {#43-averagepool}


- Description: mise en commun moyenne.
- Contraintes : sans restriction.


<!-- PDF p.320 -->

### 4.4 ArgMin {#44-argmin}


- Description: indice de la valeur minimale.
- Contraintes : sans restriction.


<!-- PDF p.320 -->

### 4.5 ArgMax {#45-argmax}


- Description: indice de la valeur maximale.
- Contraintes : sans restriction.


<!-- PDF p.320 -->

### 4.6 LotNormalisation {#46-batchnormalization}


- Description: Normalisation des lots.
- Contraintes : sans restriction.


<!-- PDF p.320 -->

### 4.7 Lancer {#47-cast}


- Description: conversion de type de données.
- Contraintes de spécification


Le SCR soutient:float32/bool/int8/float16/int32/int64; le DST soutient:float32/int8/int32/float16.



<!-- PDF p.320 -->

### 4.8 Couper {#48-clip}


- Description: couche d'activation de clipping.
- Contraintes : sans restriction.


<!-- PDF p.320 -->

### 4.9 Concat {#49-concat}


- Description: concaténation.
- Contraintes: l'axe ne supporte que {0,1,2,3}.


<!-- PDF p.320 -->

### 4.10 Convolution {#410-convolution}


- Description: Convolution.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.11 Convulsion/Déconvolution {#411-convtransposedeconvolution}


- Description: Convolution transposée.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.12 Pad ConvTranspose {#412-convtransposepad}


- Exposé succinct: ensemble du programme opérationnel.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.13 Pour {#413-cos}


- Description: fonction cosinus.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.14 Convertissez les données {#414-dataconvert}


- Description: conversion de type de données.
- Contraintes : seule la conversion du type bool/int8/float est prise en charge.


<!-- PDF p.321 -->

### 4.15 Profondeur vers l'espace {#415-depthtospace}


- Description: conversion canal/dimension spatiale.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.16 Divisé {#416-div}


- Exposé succinct: division.
- Contraintes : sans restriction.


<!-- PDF p.321 -->

### 4.17 Égal {#417-equal}


- Exposé succinct: égalité.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.18 Exp {#418-exp}


- Description: fonction exponentielle.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.19 Aplatissement {#419-flatten}


- description: Aplatissement.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.20 Rassemblement {#420-gather}


- Description: opération de collecte.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.21 Plus {#421-greater}


- Description: Plus grande que.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.22 Grande ou égalité {#422-greaterorequal}


- Description: supérieur ou égal.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.23 GRU {#423-gru}


- description: Unité de fonctionnement fermée.
- Contraintes : sans restriction.


<!-- PDF p.322 -->

### 4.24 exGRU {#424-exgru}


- description: Unité de fonctionnement fermée.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.323 -->

### 4.25 exHardSwish {#425-exhardswish}


- Description: fonction d'activation.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.323 -->

### 4.26 InstanceNormalisation {#426-instancenormalization}


- Description: normalisation d'instance.
- Contraintes : sans restriction.


<!-- PDF p.323 -->

### 4.27 exLayerNorm {#427-exlayernorm}


- Description: normalisation des couches.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.323 -->

### 4.28 Moins {#428-less}


- Description: moins que.
- Contraintes : sans restriction.


<!-- PDF p.323 -->

### 4.29 Moins ouégal {#429-lessorequal}


- Description: inférieur ou égal.
- Contraintes : sans restriction.


<!-- PDF p.323 -->

### 4.30 LogSoftmax {#430-logsoftmax}


- Description: fonction d'activation.
- Contraintes : les prises en charge par lots seulement 1.


<!-- PDF p.323 -->

### 4.31 LpNormalisation {#431-lpnormalization}


- Description: Normalisation de Lp.
- Contraintes : sans restriction.


<!-- PDF p.324 -->

### 4.32 exLRN {#432-exlrn}


- Description: Normalisation de la réponse locale.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.324 -->

### 4.33 MatMul {#433-matmul}


- Description: Multiplication de matrice multidimensionnelle.
- Contraintes : sans restriction (supporte un calcul en quatre dimensions x en quatre dimensions et en quatre dimensions x en trois dimensions).


<!-- PDF p.324 -->

### 4.34 Max {#434-max}


- Description: Valeur maximale.
- Contraintes : sans restriction.


<!-- PDF p.324 -->

### 4.35 MaxPool {#435-maxpool}


- Description: piscine max.
- Contraintes : sans restriction.


<!-- PDF p.324 -->

### 4.36 MaxRoiPool {#436-maxroipool}


- Description: piscine régionale max.
- Contraintes : sans restriction.


<!-- PDF p.324 -->

### 4.37 MaxDépool {#437-maxunpool}


- Description: piscine inverse max.
- Contraintes : sans restriction.


<!-- PDF p.324 -->

### 4.38 exMish {#438-exmish}


- Description: fonction d'activation.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.325 -->

### 4.39 Min {#439-min}


- Description: valeur minimale.
- Contraintes : sans restriction.


<!-- PDF p.325 -->

### 4.40 Mul {#440-mul}


- Description: multiplication.
- Contraintes : sans restriction.


<!-- PDF p.325 -->

### 4.41 Pad {#441-pad}


- description: Rembourrage.
- Contraintes : sans restriction.


<!-- PDF p.325 -->

### 4.42 Pow {#442-pow}


- Description: Exposé.
- Contraintes : sans restriction.


<!-- PDF p.325 -->

### 4.43 exProposal {#443-exproposal}


- Description: réseau régional de proposition.
- Contraintes : les prises en charge par lots seulement 1.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.325 -->

### 4.44 RéduireMax {#444-reducemax}


- Description: calcule Max selon les dimensions spécifiées.
- Contraintes : la sortie ne peut pas dépasser 4 dimensions.


<!-- PDF p.325 -->

### 4.45 Réduire la moyenne {#445-reducemean}


- Description: Calculs Moyenne selon les dimensions spécifiées.
- Contraintes : la sortie ne peut pas dépasser 4 dimensions.


<!-- PDF p.326 -->

### 4.46 Réduire le nombre de personnes {#446-reducesum}


- Description: calcule la somme selon les dimensions spécifiées.
- Contraintes : la sortie ne peut pas dépasser 4 dimensions.


<!-- PDF p.326 -->

### 4.47 Réduire le min {#447-reducemin}


- Description: calcule Min selon les dimensions spécifiées.
- Contraintes : la sortie ne peut pas dépasser 4 dimensions.


<!-- PDF p.326 -->

### 4.48 Reorg {#448-reorg}


- Description: Réarrangement des données.
- Contraintes : sans restriction.


<!-- PDF p.326 -->

### 4.49 Remodeler {#449-reshape}


- Description: remodelage des données.
- Contraintes : sans restriction.


<!-- PDF p.326 -->

### 4.50 Redimensionner {#450-resize}


- Description: Données d'échelle en largeur et en hauteur.
- Contraintes : les méthodes d'interpolation supportées sont bilinéaires;nearest2d.


<!-- PDF p.326 -->

### 4.51 Séquence inverse {#451-reversesequence}


- Description: inversion de séquence.
- Contraintes : sans restriction.


<!-- PDF p.326 -->

### 4.52 exRMSNorm {#452-exrmsnorm}


- Description: Normalisation racinaire moyenne carrée.
- Contraintes : sans restriction.
- Remarque : opérateur d'extension ONNX.


<!-- PDF p.327 -->

### 4,53 RoiAlign {#453-roialign}


- Description: mise en commun régionale.
- Contraintes : seul AvgPoolMode est pris en charge ; les prises en charge par lots sont uniquement de 1.


<!-- PDF p.327 -->

### 4,54 ScatterND {#454-scatternd}


- Description: Accès aux données indexées en N.
- Contraintes : sans restriction.


<!-- PDF p.327 -->

### 4.55 Péché {#455-sin}


- Description: fonction sinusoïdale.
- Contraintes : sans restriction.


<!-- PDF p.327 -->

### 4.56 Tranche {#456-slice}


- Description: Découpage.
- Contraintes : les prises en charge par lots seulement 1.


<!-- PDF p.327 -->

### 4.57 Softmax {#457-softmax}


- Description: fonction d'activation.
- Contraintes : les prises en charge par lots seulement 1.
- Note: compatible avec ONNX OPSET11.


<!-- PDF p.327 -->

### 4.58 exSoftmax13 {#458-exsoftmax13}


- Description: fonction d'activation.
- Contraintes : les prises en charge par lots seulement 1.
- Remarque : l'opérateur d'extension ONNX est compatible avec ONNX OPSET13.


<!-- PDF p.327 -->

### 4.59 SpaceToDetph {#459-spacetodetph}


- Description: convertit les dimensions spatiales en dimensions du canal.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.60 Séparer {#460-split}


- Exposé succinct: fractionnement des données.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.61 TU {#461-sqrt}


- Description: racine carrée.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.62 Presse {#462-squeeze}


- Description: Presse les dimensions des données.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.63 Sous-section {#463-sub}


- Description: soustraction.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.64 Tanh {#464-tanh}


- Description: tangent hyperbolique.
- Contraintes : sans restriction.


<!-- PDF p.328 -->

### 4.65 Tile {#465-tile}


- Description: étend les données par copie.
- Contraintes : support de taille par lots seulement 1; la radiodiffusion n'est pas soutenue.


<!-- PDF p.328 -->

### 4.66 Transposition {#466-transpose}


- Exposé succinct: transposition.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.67 Élevé {#467-upsample}


- Description: relevé de l'échantillon.
- Contraintes : les méthodes d'interpolation supportées sont bilinéaires;nearest2d.


<!-- PDF p.329 -->

### 4.68 Pas {#468-not}


- Description: logique par élément NON.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.69 où {#469-where}


- Description: sélectionne les données par masque.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.70 Erf {#470-erf}


- Description: fonction d'erreur.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.71 Étage {#471-floor}


- Description: fonction de plancher.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.72 Mod. {#472-mod}


- Description: fonction modulo.
- Contraintes : sans restriction.


<!-- PDF p.329 -->

### 4.73 exMeanVarianceNormalization {#473-exmeanvariancenormalization}


- Description: Normalisation de la variation moyenne.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4,74 et {#474-and}


- Description: Fonction ET.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.75 Rassemblements {#475-gatherelements}


- Description: rassemblement d'éléments.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.76 Journal {#476-log}


- Description: Fonction de journal.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.77 exDataConvert {#477-exdataconvert}


- description: conversion de précision.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.78 Espace à la fin {#478-spacetodepth}


- Description: transformation de la dimension.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.79 SoftmaxMasque {#479-softmaxmask}


- Description: fonction d'activation fusion où et softmax.
- Contraintes : sans restriction.


<!-- PDF p.330 -->

### 4.80 TransposeReforme {#480-transposereshape}


- Exposé succinct: ensemble du programme opérationnel.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.81 ReformageTranspose {#481-reshapetranspose}


- Exposé succinct: ensemble du programme opérationnel.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.82 RéduitL2 {#482-reducel2}


- Description: Norme L2 sur un axe.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.83 CalqueNormalisation {#483-layernormalization}


- Description: standardisation des couches.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.84 Passé {#484-passthrough}


- Description: connexion directe.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.85 Élargir {#485-expand}


- Description: Réplication ou expansion de données tensor.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.86 Sigmoïde {#486-sigmoid}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.331 -->

### 4.87 Tanh {#487-tanh}


- Description: fonction trigonométrique.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4,88 Cos {#488-cos}


- Description: fonction trigonométrique.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.89 Péché {#489-sin}


- Description: fonction trigonométrique.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.90 exSwish {#490-exswish}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.91 exGlu {#491-exglu}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.92 exGelu {#492-exgelu}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.93 exWindow {#493-exwindow}


- Description: exWindow dérive de Swin-Transformer window&#95; partition et window&#95;reverse.
- Contraintes : sans restriction.


<!-- PDF p.332 -->

### 4.94 exNorm {#494-exnorm}


- Description: avec le mode défini pour ‘pixel', exNorm utilise PixelNorm. Si le mode est omis, exNorm


utilise LayerNorm par défaut.


- Contraintes : sans restriction.


<!-- PDF p.333 -->

### 4.95 Cycle {#495-round}


- Description: saturation des données.
- Contraintes : sans restriction.


<!-- PDF p.333 -->

### 4.96 Haut de la page {#496-topk}


- Description: récupère les valeurs K supérieures.
- Contraintes : sans restriction.


<!-- PDF p.333 -->

### 4.97 exSwooshR {#497-exswooshr}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.333 -->

### 4.98 exSwooshL {#498-exswooshl}


- Description: fonction d'activation.
- Contraintes : sans restriction.


<!-- PDF p.333 -->

### 4.99 UnHot {#499-onehot}


- Description: Encodage à une seule chaleur.
- Contraintes : sans restriction.


<!-- PDF p.335 -->

## Restrictions relatives aux entrées/sorties de modèles {#model-inputoutput-restrictions}



<!-- PDF p.335 -->

### 5.1 Restrictions d'entrée du modèle {#51-model-input-restrictions}


- (1) Ces contraintes d'alignement ne s'appliquent qu'aux API à copie zéro, et non aux API ordinaires.
- (2) L'alignement de la largeur d'entrée peut être interrogé par l'intermédiaire de l'attribut zero-copie API w&#95;stride. Note: w&#95;stride ne peut pas être modifié.
- (3) Seule la largeur d'entrée a des exigences d'alignement en fonction du canal; d'autres dimensions sont illimitées.
- (4) Si la moyenne et l'échelle ne sont pas nécessaires, configurer la moyenne et l'échelle en 0 et 1 respectivement.
- (5) Si channel&gt;4, moyenne/échelle n'utiliser que la première valeur, moyenne&#91;0&#93; et scale&#91;0&#93;, pour tous les canaux.
- (6) Si la première couche est flottante, il n'y a pas de fonctionnement quantique.
- (7) RV1106/RV1103/RV1103B ne supporte pas les opérations moyennes/échelles/quantes du CPU.
- (8) Voir Rockchip&#95;RKNPU&#95;User&#95;Guide&#95;RKN&#95;SDK pour une utilisation détaillée.


<!-- PDF p.336 -->

#### 5.1.1 RK3566/RK3568 {#511-rk3566rk3568}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.336](/assets/localized/figures/en/85f42851d9d874b5dd37.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3566/RK3568 | Int8 | 4 | uint8 | NPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | Int8 | NPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | flotteur16 | CPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | uint8 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | Int8 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | flotteur16 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt; 1024 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128) |

| État | Formule |
| --- | --- |
| B (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt; 1024 &#42; N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128) |
| B / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| B / Convulsions/Déconvolution | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128) |



<!-- PDF p.336 -->

#### 5.1.2 RK3588 {#512-rk3588}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.336](/assets/localized/figures/en/2a7c1f30c3316aa240d1.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3588 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3588 | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 8192 |
| A/ Convolution | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 3) |
| A / Convolution de profondeur | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 2048), 3) |
| A/ConvTransposer/Déconvolution | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 3) |

| État | Formule |
| --- | --- |
| B (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 1024 &#42; N |
| B (2) | largeur &lt;= 8192 |
| B/ Convolution | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 3) |
| B / Convolution de profondeur | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 2048), 3) |
| B / Convulsions/Déconvolution | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 3) |



<!-- PDF p.337 -->

#### 5.1.3 RV1103/RV1106 {#513-rv1103rv1106}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.337](/assets/localized/figures/en/a61bc1b0f37af0f1f9d3.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RV1103/RV1106 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |

> L'en-tête original fait référence à la note 9, mais les notes d'entrée fournies ne sont que de 1 à 8. La note 9 n'a pas été trouvée et n'est pas inventée.



<!-- PDF p.337 -->

#### 5.1.4 RK3562 {#514-rk3562}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.337](/assets/localized/figures/en/394e7c34a5da8203e145.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3562 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3562 | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |

| État | Formule |
| --- | --- |
| B (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| B / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| B / Convulsions/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |



<!-- PDF p.338 -->

#### 5.1.5 RK3576/RV1126B {#515-rk3576rv1126b}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.338](/assets/localized/figures/en/f723083815c331ab90c5.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3576/RV1126B | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 2048) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |

| État | Formule |
| --- | --- |
| B (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| B / Convolution de profondeur | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 2048), 3) |
| B / Convulsions/Déconvolution | N = 12 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |



<!-- PDF p.338 -->

#### 5.1.6 RK2118 {#516-rk2118}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.338](/assets/localized/figures/en/70c5cafa78135d00a04a.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK2118 | flotteur16 | 4 | flotteur16 | CPU | 4 | 1 | A | Sans restriction |
| RK2118 | flotteur16 | Pas 4 dimensions | flotteur16 | CPU | 1 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |



<!-- PDF p.338 -->

#### 5.1.7 RV1103B {#517-rv1103b}



![Original chinois: restrictions d'alignement des entrées de modèles — PDF p.338](/assets/localized/figures/en/f957368a35e3364eb67f.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RV1103B/RV1106B | Int8 | 4 | uint8 | NPU | 8 | 1 | A | Sans restriction |
| RV1103B/RV1106B | Int8 | 4 | Int8 | NPU | 8 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
| --- | --- |
| A (1) | largeur &#42; dilatation&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation&#95;kernel&#95;h &#42; dilatation&#95;kernel&#95;w) / 128), 2) |

> L'en-tête original fait référence à la note 9, mais les notes d'entrée fournies ne sont que de 1 à 8. La note 9 n'a pas été trouvée et n'est pas inventée.



<!-- PDF p.339 -->

### 5.2 Limites de sortie du modèle {#52-model-output-restrictions}


- (1) Pour un tenseur de sortie NHWC, l'alignement est nécessaire lorsque la conversion de sortie est effectuée par le NPU; la conversion du processeur n'a pas d'exigence d'alignement.
- (2) La précision de sortie int8/float16 indique le type de données de sortie original du dernier calque du modèle.
- (3) Pour la sortie NCHW implémentée sur le NPU à l'aide d'une interface à copie zéro, attribuer la mémoire de sortie selon la taille demandée.
- (4) Pour la sortie NC1HWC2, attribuer la mémoire de sortie selon la taille demandée.


<!-- PDF p.339 -->

#### 5.2.1 RK3566/RK3568 {#521-rk3566rk3568}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RK3566 /RK3568 | Int8 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3566 /RK3568 | Int8 | 4 dimensions | NHWC | Pays alignés à 8 | Aucun |
| RK3566 /RK3568 | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 16; dernière couche de type non-convolution : alignée à 8. | H&#42;W aligné sur 4 |
| RK3566 /RK3568 | Int8 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3566 /RK3568 | flotteur16 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3566 /RK3568 | flotteur16 | 4 dimensions | NHWC | Pays alignés à 4 |  |
| RK3566 /RK3568 | flotteur16 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée sur 8; dernière couche de type non convolution : alignée sur 4. | H&#42;W aligné sur 4 |
| RK3566 /RK3568 | flotteur16 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3566 /RK3568 | Sans restriction | Pas 4 dimensions | UNDEFINE | Aucun | Aucun |



<!-- PDF p.339 -->

#### 5.2.2 RK3588 {#522-rk3588}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RK3588 | Int8 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3588 | Int8 | 4 dimensions | NHWC | Alignement sur 16 | Aucun |
| RK3588 | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 32; dernière couche de type non-convolution : alignée à 16. | H&#42;W aligné sur 4 |
| RK3588 | Int8 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3588 | flotteur16 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3588 | flotteur16 | 4 dimensions | NHWC | Pays alignés à 8 | Aucun |
| RK3588 | flotteur16 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 16; dernière couche de type non-convolution : alignée à 8. | H&#42;W aligné sur 4 |
| RK3588 | flotteur16 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3588 | Sans restriction | Pas 4 dimensions | UNDEFINE | Aucun | Aucun |



<!-- PDF p.340 -->

#### 5.2.3 RV1103/RV1106 {#523-rv1103rv1106}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RV1103 /RV1106 | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 32; dernière couche de type non-convolution : alignée à 16. | H&#42;W aligné sur 4 |
| RV1103 /RV1106 | Int8 | 4 dimensions | NHWC | Aucun | Aucun |



<!-- PDF p.340 -->

#### 5.2.4 RK3562 {#524-rk3562}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RK3562 | Int8 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3562 | Int8 | 4 dimensions | NHWC | Aucun | Aucun |
| RK3562 | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 32; dernière couche de type non-convolution : alignée à 16. | H&#42;W aligné sur 4 |
| RK3562 | Int8 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3562 | flotteur16 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3562 | flotteur16 | 4 dimensions | NHWC | Aucun | Aucun |
| RK3562 | flotteur16 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 16; dernière couche de type non-convolution : alignée à 8. | H&#42;W aligné sur 4 |
| RK3562 | flotteur16 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3562 | Sans restriction | Pas 4 dimensions | UNDEFINE | Aucun | Aucun |



<!-- PDF p.340 -->

#### 5.2.5 RK3576/RV1126B {#525-rk3576rv1126b}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RK3576/ RV1126B | Int8 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3576/ RV1126B | Int8 | 4 dimensions | NHWC | Aucun | Aucun |
| RK3576/ RV1126B | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 32; dernière couche de type non-convolution : alignée à 16. | H&#42;W aligné sur 4 |
| RK3576/ RV1126B | Int8 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3576/ RV1126B | flotteur16 | 4 dimensions | NCHW | Aucun | Aucun |
| RK3576/ RV1126B | flotteur16 | 4 dimensions | NHWC | Aucun | Aucun |
| RK3576/ RV1126B | flotteur16 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée à 16; dernière couche de type non-convolution : alignée à 8. | H&#42;W aligné sur 4 |
| RK3576/ RV1126B | flotteur16 | 4 dimensions | UNDEFINE | Aucun | Aucun |
| RK3576/ RV1126B | Sans restriction | Pas 4 dimensions | UNDEFINE | Aucun | Aucun |



<!-- PDF p.341 -->

#### 5.2.6 RK2118 {#526-rk2118}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RK2118 | flotteur16 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée sur 8; dernière couche de type non convolution : alignée sur 4. | H&#42;W aligné sur 4 |
| RK2118 | flotteur16 | 4 dimensions | NHWC | Aucun | Aucun |
| RK2118 | flotteur16 | Pas 4 dimensions | UNDEFINE | Aucun | Aucun |



<!-- PDF p.341 -->

#### 5.2.7 RV1103B/RV1106B {#527-rv1103brv1106b}



| Plateforme de puces | Précision de sortie du modèle | Dimensions des produits | Cadre de mise en page des produits | Exigences relatives à l'alignement des voies | Exigences d'alignement H&#42;W |
| --- | --- | --- | --- | --- | --- |
| RV1103B/ RV1106B | Int8 | 4 dimensions | NC1HWC2 | Dernière couche de type convolution : alignée sur 8; dernière couche de type non-convolution : alignée sur 8. | H&#42;W aligné sur 4 |
| RV1103B/ RV1106B | Int8 | 4 dimensions | NHWC | Aucun | Aucun |



<!-- PDF p.343 -->

## Notes spéciales {#special-notes}



**Contenu**


- Notes spéciales
  - dilaté&#95;kernel&#95;h
  - dilaté&#95;kernel&#95;w


<!-- PDF p.343 -->

### 6.1 dilaté&#95;kernel&#95;h {#61-dilated_kernel_h}



```text
dilated_kernel_h=kernel_h*dilations_h‑dilations_h+1
```



<!-- PDF p.343 -->

### 6.2 dilaté&#95;kernel&#95;w {#62-dilated_kernel_w}



```text
dilated_kernel_w=kernel_w*dilations_w‑dilations_w+1
```



{% endraw %}
