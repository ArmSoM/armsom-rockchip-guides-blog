---
title: RKNN2 V2.5.0 · Support et contraintes de l'opérateur CPU
description: RKNN2 V2.5.0 · Support et contraintes de l'opérateur CPU · Compléter les paramètres et les contraintes de l'opérateur à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · Support et contraintes de l'opérateur CPU · Compléter les paramètres et les contraintes de l'opérateur à partir de la source V2.5.0.
translation_key: rknn-v250-operators-cpu
slug: rknn-v250-operators-cpu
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
- RKNN2
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cette référence de plate-forme RKNN2 V2.5.0 aide les développeurs ArmSoM à sélectionner et adapter les modèles. Il n'établit pas de support sur chaque carte ArmSoM: vérifier la carte SoC, Toolkit2, Runtime, pilote NPU et versions BSP. La source ne spécifie aucune version universelle du noyau Linux. Aucune validation matérielle ArmSoM n'a été effectuée.

Source: RKNN2 chinois et anglais, respectivement, pour les opérateurs et les contraintes. Le chinois suit l'édition chinoise; l'anglais, le russe et l'allemand suivent l'édition anglaise. Les contraintes liées à la plate-forme demeurent distinctes. Le PDF anglais contient des chiffres d'entrées-sorties et des tableaux de sortie chinois; leur provenance est conservée avec des tableaux localisés modifiables. Les orthographes sources comme ConvTranpose et les équations LSTM/GRU originales sont conservées; ces équations ne sont pas des corrections aux implémentations SDK.

Pages sources: CN 353-366; EN 363-376.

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

[RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

**RKNN2 V2.5.0 · Support et contraintes de l'opérateur CPU**

[RKNN2 V2.5.0 · Support et contraintes de l'opérateur GPU](/fr/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution](/fr/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## Spécifications du CPU OP {#cpu-op-specifications}

## Remarque : {#note}

- RK2118 ne supporte pas tous les opérateurs de processeur
- RV1106/RV1103/RV1106B/RV1103B ne prend en charge que certains opérateurs de processeurs comme suit:
    - Concat, DataConvert, Div, exLayerNorm, Exp, Gather, ReduceL2, ReduceMax, Reshape, ScatterND,Softmax,Pow

## Ajouter {#add}

- Description: Opération d'ajout
- Contraintes de spécification: Aucune limitation

## Pois moyen {#averagepool}

- Description: Mise en commun moyenne
- Contraintes de spécification: Aucune limitation

## ArgMin {#argmin}

- Description: Renvoie l'index de la valeur minimale
- Contraintes de spécification: Aucune limitation

## ArgMax {#argmax}

- Description: Renvoie l'index de la valeur maximale
- Contraintes de spécification: Aucune limitation

## LotNormalisation {#batchnormalization}

- Description: Normalisation par lots
- Contraintes de spécification: Aucune limitation

## Lancer {#cast}

- Description: Conversion des types de données
- Contraintes de spécification: Supports SRC:float32/bool/int8/float16/int32/int64 Supports DST:float32/int8/int32/float16

## Couper {#clip}

- description: Clipping couche d'activation
- Contraintes de spécification: Aucune limitation

## Concat {#concat}

- Description: Opération de concaténation
- Contraintes de spécification: l'axe ne supporte que {0,1,2,3}

## Convolution {#convolution}

- Description: Opération de convolution
- Contraintes de spécification: Aucune limitation

## ConvTranspose/Déconvolution {#convtransposedeconvolution}

- description: Convolution transposée
- Contraintes de spécification: Aucune limitation

## Pad ConvTranspose {#convtransposepad}

- description: Opérateur combiné
- Contraintes de spécification: Aucune limitation

## Parce que {#cos}

- description: Fonction Cosine
- Contraintes de spécification: Aucune limitation

## Convertissez les données {#dataconvert}

- Description: Conversion des types de données
- Contraintes de spécification: seule la conversion du type bool/int8/float est prise en charge

## Profondeur vers l'espace {#depthtospace}

- description: Conversion de la direction de la voie vers l'espace
- Contraintes de spécification: Aucune limitation

## Div {#div}

- Description: Exploitation de la Division
- Contraintes de spécification: Aucune limitation

## Égal {#equal}

- Exposé succinct: égal à
- Contraintes de spécification: Aucune limitation

## Exp. {#exp}

- description: Fonction expanentielle
- Contraintes de spécification: Aucune limitation

## Aplati {#flatten}

- description: Exploitation aplatie
- Contraintes de spécification: Aucune limitation

## Rassemblement {#gather}

- Exposé succinct: Collecter les données
- Contraintes de spécification: Aucune limitation

## Plus grande {#greater}

- Exposé succinct: Plus grand que
- Contraintes de spécification: Aucune limitation

## Plus ou moins {#greaterorequal}

- Description: Plus ou moins grande que
- Contraintes de spécification: Aucune limitation

## GRU {#gru}

- Exposé succinct : Unité de gestion en continu
- Contraintes de spécification: Aucune limitation

## exGRU {#exgru}

- Exposé succinct : Unité de gestion en continu
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## exHardSwish {#exhardswish}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## InstanceNormalisation {#instancenormalization}

- description: Normalisation des cas
- Contraintes de spécification: Aucune limitation

## exLayerNorm {#exlayernorm}

- Description: Normalisation des couches
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## Moins {#less}

- description: Moins de
- Contraintes de spécification: Aucune limitation

## Moins ouEqual {#lessorequal}

- Description: Moins de
- Contraintes de spécification: Aucune limitation

## LogSoftmax {#logsoftmax}

- Description: Fonction d'activation
- Contraintes de spécification: batchsize ne supporte que 1

## LpNormalisation {#lpnormalization}

- Description: Normalisation de la Lp
- Contraintes de spécification: Aucune limitation

## exLRN {#exlrn}

- Description: Normalisation des réponses locales
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## MatMul {#matmul}

- Description: Multiplication de matrices multidimensionnelles
- Contraintes de spécification: Aucune limitation (4D x 4D et 4D x 3D calcul sont pris en charge)

## Max. {#max}

- Description: Maximum
- Contraintes de spécification: Aucune limitation

## MaxPool {#maxpool}

- description: Mise en commun maximale
- Contraintes de spécification: Aucune limitation

## MaxiPool {#maxroipool}

- description: Piscine de la région Max
- Contraintes de spécification: Aucune limitation

## MaxDépool {#maxunpool}

- description: Mise en commun inverse de Max
- Contraintes de spécification: Aucune limitation

## exMish {#exmish}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## Min. {#min}

- Description: Valeur minimale
- Contraintes de spécification: Aucune limitation

## Mousse {#mul}

- Exposé succinct: Multiplication
- Contraintes de spécification: Aucune limitation

## Pad {#pad}

- description: Paddding
- Contraintes de spécification: Aucune limitation

## Pow {#pow}

- description: Exposé des motifs
- Contraintes de spécification: Aucune limitation

## exProposal {#exproposal}

- Description: Réseau régional de propositions
- Contraintes de spécification: batchsize ne supporte que 1
    - Note: ONNX extension operator

## RéduireMax {#reducemax}

- Description: Calculer Max selon la dimension spécifiée
- Contraintes de spécification: la dimension de sortie ne peut pas dépasser 4 dimensions

## Réduire la moyenne {#reducemean}

- Description: Calculer la moyenne le long de la dimension spécifiée
- Contraintes de spécification: la dimension de sortie ne peut pas dépasser 4 dimensions

## Réduire le sperme {#reducesum}

- Description: Calculer la somme le long de la dimension spécifiée
- Contraintes de spécification: la dimension de sortie ne peut pas dépasser 4 dimensions

## RéduireMin {#reducemin}

- Description: Calculer la min le long de la dimension spécifiée
- Contraintes de spécification: la dimension de sortie ne peut pas dépasser 4 dimensions

## Reorg {#reorg}

- Description: Réorganisation des données
- Contraintes de spécification: Aucune limitation

## Remodeler {#reshape}

- Description: Changement de forme des données
- Contraintes de spécification: Aucune limitation

## Redimensionner {#resize}

- Description: Échelle de la largeur/hauteur des données
- Contraintes de spécification: les méthodes d'interpolation supportées sont bilinéaires; le plus proche2d

## Séquence inversée {#reversesequence}

- description: Inversion de séquence
- Contraintes de spécification: Aucune limitation

## exRMSNorm {#exrmsnorm}

- Description: Normalisation carrée moyenne des racines
- Contraintes de spécification: Aucune limitation
    - Note: ONNX extension operator

## Pays {#roialign}

- Description: Mise en commun régionale
- Contraintes de spécification: seul AvgPoolMode est pris en charge, batchsize supporte seulement 1

## Éparpillement {#scatternd}

- Description: Collecte d'indices en N
- Contraintes de spécification: Aucune limitation

## Péché {#sin}

- Description: Fonction sinusoïdale
- Contraintes de spécification: Aucune limitation

## Tranche {#slice}

- description: Exploitation des tranches
- Contraintes de spécification: batchsize ne supporte que 1

## Souplemax {#softmax}

- Description: Fonction d'activation
- Contraintes de spécification: batchsize ne supporte que 1
    - Note: consistent with the ONNX OPSET11 specification

## exSoftmax13 {#exsoftmax13}

- Description: Fonction d'activation
- Contraintes de spécification: batchsize ne supporte que 1
    - Note: ONNX extension operator, consistent with the ONNX OPSET13 specification

## Espace à Détph {#spacetodetph}

- description: Conversion de la direction spatiale vers le canal
- Contraintes de spécification: Aucune limitation

## Séparer {#split}

- Description: Données fractionnées
- Contraintes de spécification: Aucune limitation

## - Non. {#sqrt}

- description: Racine carrée
- Contraintes de spécification: Aucune limitation

## Pressez {#squeeze}

- description: Dimensions des données de pression
- Contraintes de spécification: Aucune limitation

## Sous-programme {#sub}

- Description: Soustraction
- Contraintes de spécification: Aucune limitation

## Tanh {#tanh}

- description: Fonction tangente hyperbolique
- Contraintes de spécification: Aucune limitation

## Tuile {#tile}

- Description: Étendre et copier les données
- Contraintes de spécification: batchsize seulement supporte 1, radiodiffusion n'est pas supportée

## Transpose {#transpose}

- Description: Calcul de la transposition
- Contraintes de spécification: Aucune limitation

## L'échantillon supérieur {#upsample}

- description: Haut de gamme
- Contraintes de spécification: les méthodes d'interpolation supportées sont bilinéaires; le plus proche2d

## Pas {#not}

- Description: Négation par élément
- Contraintes de spécification: Aucune limitation

## où {#where}

- description: Rassemblement par masque
- Contraintes de spécification: Aucune limitation

## Erf {#erf}

- Description: Fonction d'erreur (Erf)
- Contraintes de spécification: Aucune limitation

## Plancher {#floor}

- description: Fonction de fonctionnement du plancher
- Contraintes de spécification: Aucune limitation

## Mod. {#mod}

- Description: Fonction Modulo
- Contraintes de spécification: Aucune limitation

## exMeanVarianceNormalization {#exmeanvariancenormalization}

- Description: Fonction de normalisation moyenne de la variance
- Contraintes de spécification: Aucune limitation

## Et {#and}

- Description: Fonction ET
- Contraintes de spécification: Aucune limitation

## Rassemblements {#gatherelements}

- Description: Fonction de collecte d'éléments
- Contraintes de spécification: Aucune limitation

## Journal {#log}

- Description: Fonction de journal
- Contraintes de spécification: Aucune limitation

## exDataConvert {#exdataconvert}

- description: Conversion de précision
- Contraintes de spécification: Aucune limitation

## Espace à la fin {#spacetodepth}

- Exposé succinct: Transformation de la dimension
- Contraintes de spécification: Aucune limitation

## Mâche {#softmaxmask}

- Description: fonction d'activation softmax où la fusion
- Contraintes de spécification: Aucune limitation

## TransposeReforme {#transposereshape}

- description: Opérateur combiné
- Contraintes de spécification: Aucune limitation

## ReformageTranspose {#reshapetranspose}

- description: Opérateur combiné
- Contraintes de spécification: Aucune limitation

## RéduitL2 {#reducel2}

- Description: Norme L2 sur un axe
- Contraintes de spécification: Aucune limitation

## CalqueNormalisation {#layernormalization}

- Description: Normalisation des couches
- Contraintes de spécification: Aucune limitation

## Passé {#passthrough}

- description: Connexion directe
- Contraintes de spécification: Aucune limitation

## Élargir {#expand}

- Description: Copie ou extension de données de Tensor
- Contraintes de spécification: Aucune limitation

## Sigmoïde {#sigmoid}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## Tanh {#tanh-1}

- Description: Fonctions trigonométriques
- Contraintes de spécification: Aucune limitation

## Parce que {#cos-1}

- Description: Fonctions trigonométriques
- Contraintes de spécification: Aucune limitation

## Péché {#sin-1}

- Description: Fonctions trigonométriques
- Contraintes de spécification: Aucune limitation

## exSwish {#exswish}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## exGlu {#exglu}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## exGelu {#exgelu}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## exWindow {#exwindow}

- Description: exWindow provient des opérations window\_partition et window\_revers de Swin-Transformer
- Contraintes de spécification: Aucune limitation

## exNorm {#exnorm}

- Description: Lorsque le mode est réglé sur 'pixel', exNorm utilisera PixelNorm pour la normalisation. Lorsque le mode est omis, exNorm utilise LayerNorm pour la normalisation par défaut.
- Contraintes de spécification: Aucune limitation

## Cycle {#round}

- Description: Saturation des données
- Contraintes de spécification: Aucune limitation

## Haut de page {#topk}

- Description: Obtenez les valeurs classées en K
- Contraintes de spécification: Aucune limitation

## exSwooshR {#exswooshr}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## exSwooshL {#exswooshl}

- Description: Fonction d'activation
- Contraintes de spécification: Aucune limitation

## UnHot {#onehot}

- description: Encodage à une chaleur
- Contraintes de spécification: Aucune limitation

## Cumsum {#cumsum}

- Description: Somme cumulée le long de la dimension spécifiée
- Contraintes de spécification: Aucune limitation
{% endraw %}
