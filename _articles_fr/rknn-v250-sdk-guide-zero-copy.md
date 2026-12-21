---
title: RKNN2 SDK V2.5.0 · Interfaces à copie zéro et contraintes d'E/S
description: RKNN2 SDK V2.5.0 · Interfaces à copie zéro et contraintes d'entrée/sortie · Série complète de guides de développement
excerpt: Interfaces à copie zéro et contraintes d'E/S
translation_key: rknn-v250-sdk-guide-zero-copy
slug: rknn-v250-sdk-guide-zero-copy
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

**RKNN2 SDK V2.5.0 · 8/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

** Interfaces de copie et contraintes d'entrée/sortie**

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

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 3.1.6 Interface RKNN pour le temps d'exécution zéro-copie {#316-rknn-runtime-zero-copy-interface}

#### 3.1.6.1 INTRODUCTION DE LA ZÉROCOPIE {#3161-zero-copy-introduction}

Actuellement, il existe deux groupes d'API disponibles sur RK3562 / RK3566 / RK3568 / RK3576 / RK3588 / RV1126B, à savoir l'interface générale de l'API et l'interface API du processus à copie zéro, et la série RV1103 / RV1106 prend en charge l'interface API du processus à copie zéro. Pour un code d'exemple à copie zéro, reportez-vous au répertoire examples/rknn_zero_copy sous le projet rknpu2. Pour des informations détaillées et le dépôt de code de rknpu2, veuillez consulter le lien: https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2.

Lors de l'inférence sur un modèle RKNN, les données brutes passent par trois processus majeurs : le traitement d'entrée, le NPU exécutant le modèle et le traitement de sortie. Actuellement, selon le format d'entrée et la méthode de quantification du modèle, il y a deux flux de traitement à l'intérieur de l'interface : l'API générale et l'API à copie zéro, comme le montrent les figures 3-5 et 3-6. La principale différence entre les deux groupes d'API est que chaque fois que les données du cadre sont mises à jour, l'interface générale doit copier les données attribuées par le module externe dans la mémoire d'entrée de l'exécution NPU, tandis que l'interface du processus de copie zéro utilise directement la mémoire pré- allouée (y compris la mémoire créée par l'exécution NPU ou créée par d'autres cadres externes, comme le cadre DRM), ce qui réduit le coût de la copie de mémoire, offre de meilleures performances et utilise moins de bande passante. Lorsque les données d'entrée de l'utilisateur n'ont qu'une adresse virtuelle, seule l'interface générale de l'API peut être utilisée; lorsque les données d'entrée de l'utilisateur ont une adresse physique ou fd, les deux groupes d'interfaces peuvent être utilisés. L'API générale et l'API à copie zéro ne peuvent pas être appelés de manière mixte.

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p071-vector-731.webp)

Figure 3-5 Débit de traitement des données de l'API générale

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p071-vector-734.webp)

Figure 3-6 Flux de traitement des données de l'API à copie zéro

1. API générale

Le débit de l'API générale est illustré à la figure 3-5. La normalisation, la quantification, la conversion de la disposition des données et la déquantisation des données exécutées sur le CPU (lorsque les exigences d'entrée en copie zéro sont satisfaites, la normalisation et la quantisation effectuées sur le NPU, mais les données d'entrée doivent encore être copiées par le CPU dans le tampon d'entrée du modèle), tandis que l'inférence du modèle lui-même fonctionne sur le NPU.

1. API de copie zéro

Le débit de l'API à copie zéro est illustré à la figure 3-6. Il optimise le flux de traitement des données de l'API générale : avec l'API à copie zéro, la normalisation, la quantification et l'inférence du modèle, tous sont exécutés sur le NPU, tandis que la conversion de la disposition des données de sortie et le processus de déquantisation sont exécutés sur le CPU ou le NPU. L'API à copie zéro traite le flux de données d'entrée plus efficacement que l'API générale.

Les conditions d'utilisation du scénario de la copie zéro sont indiquées dans le tableau suivant:

Tableau 3-2 Besoins en matière d ' entrée sur copie zéro

| Dimensions d'entrée | RV1103B / RV1106B / RK3566 / RK3568 | RK3562 / RK3576 / RK3588 / RV1103 / RV1106 / RV1126B |
| --- | --- | --- |
| 4 dimensions, nombre de canaux est 1, 3, 4 | Largeur alignée de 8 octets | Largeur alignée de 16 octets |
| Pas 4 dimensions | Taille totale alignée sur 8 octets | Taille totale alignée sur 16 octets |

#### 3.1.6.2 C PROCESSUS DE ZÉRO-COPIE D'API {#3162-c-api-zero-copy-process}

L'interface API à copie zéro utilise la structure rknn_tensor_memory, qui doit être créée et définie avant l'inférence, et les informations de mémoire dans la structure sont lues après l'inférence. Selon que l'utilisateur doit attribuer lui-même la mémoire du module (entrée/sortie/poids/résultats intermédiaires) et sur la représentation de la mémoire (descripteur de fichier/adresse physique, etc.), il existe les trois processus d'appel à copie zéro typiques suivants, comme le montre la figure 3-7 à la figure 3-9. Les parties en rouge indiquent les interfaces et les structures de données spécialement ajoutées pour la copie zéro, et l'italique indique les structures de données passées entre les appels d'interface.

Mémoire d'entrée/sortie attribuée par l'exécution

![Figure 3-7 Processus d'appel d'interface API à copie zéro (entrée/sortie attribuée en interne)](/assets/images/rknn-v250/sdk-guide/en/p073-figure-01.webp)

Figure 3-7 Processus d'appel d'interface API à copie zéro (entrée/sortie attribuée en interne)

Comme le montre la figure 3-7, lorsque la mémoire entrée/sortie est attribuée par l'exécution, l'interface rknn_create_mem() est appelée à créer la structure rknn_tensor_memory, et rknn_set_io_mem() définit les structures entrée et sortie rknn_tensor_memory.

La structure d'information de mémoire entrée/sortie créée par l'interface rknn_create_mem() contient le membre de descripteur de fichier et l'adresse physique. L'interface RGA utilise les informations de mémoire attribuées par le NPU: preprocess_rga() représente l'interface RGA, stream_fd représente les données de mémoire de la source d'entrée de l'interface RGA et postprocess_cpu() représente l'implémentation du processeur de post-traitement.

Mémoire d'entrée/sortie distribuée externement

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p074-vector-754.webp)

Figure 3-8 Processus d'appel d'interface API à copie zéro (entrée/sortie attribuée de l'extérieur)

Comme le montre la figure 3-8, lorsque la mémoire entrée/sortie est attribuée à l'extérieur, les interfaces rknn_create_mem_from_fd() / rknn_create_mem_from_phys() sont appelées pour créer la structure rknn_tensor_memory et rknn_set_io_mem() définit les structures d'entrée et de sortie rknn_tensor_memory. flush_cache indique que l'utilisateur doit appeler l'interface associée au type de mémoire attribué pour vider le cache de sortie.

Mémoire de résultat externe attribuée

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p075-vector-771.webp)

Figure 3-9 Processus d'appel d'interface API à copie zéro (apport/sortie/poids/résultats intermédiaires attribués à l'extérieur)

Comme le montre la figure 3-9, lorsque la mémoire de résultat entrée/sortie/poids/intermédiaire est attribuée de l'extérieur, les interfaces rknn_create_mem_from_fd() / rknn_create_mem_from_phys() sont appelées à créer la structure rknn_tensor_memory, rknn_set_io_mem() définit les structures d'entrée et de sortie rknn_tensor_memory, et rknn_set_weight_mem() / rknn_set_internal_mem() définissent les structures de poids/de résultat intermédiaire rknn_tensor_memory.

#### 3.1.6.3 C UTILISATION DE LA ZÉROCOPIE {#3163-c-api-zero-copy-usage}

En prenant la figure 3-7, le processus d'appel d'interface API à copie zéro (entrée/sortie attribuée en interne), par exemple, l'utilisation est la suivante :

rknn_query()

Entrée :

Utilisez RKNN_QUERY_NATIVE_INPUT_ATTR pour interroger les attributs associés (note, pas RKNN_QUERY_INPUT_ATTR). Lorsque la mise en page demandée (également appelée mise en page) diffère, la façon de pré-traitement des données à l'avance diffère également. Cette méthode interroge la mise en page et le type d'entrée qui sont optimaux pour l'efficacité matérielle.

Les cas d'entrée de rknn_query() sont les suivants:

a. Lorsque la mise en page est RKNN_TENSOR_NCHW , l'entrée est généralement 4 dimensions et le type de données est bool ou int64. Lorsque les données sont transmises au NPU, elles doivent également être disposées au format NCHW pour le NPU.

b. Lorsque la mise en page est RKNN_TENSOR_NHWC , l'entrée est généralement 4 dimensions et le type de données est flot32/float16/int8/uint8, et le nombre de canaux d'entrée est 1, 3 ou 4. Lorsque les données sont transmises au NPU, elles doivent également être présentées au format NHWC pour le NPU. Notez que lorsque pass_through=1 , la largeur peut devoir être alignée sur les étriers, selon la valeur de w_stride demandée.

c. Lorsque la mise en page est RKNN_TENSOR_NC1HWC2 , l'entrée est généralement 4 dimensions et le type de données est float16/int8, et le nombre de canaux d'entrée n'est pas 1, 3 ou 4. Lorsque pass_through=0 , les données d'entrée sont disposées au format NHWC et l'interface effectue en interne la conversion du processeur de NHWC en NC1HWC2 ; lorsque pass_through=1 , les données d'entrée sont disposées au format NC1HWC2, et l'utilisateur doit les convertir à l'extérieur.

d. Lorsque la mise en page est RKNN_TENSOR_UNDEFINED , l'entrée n'est généralement pas 4 dimensions. Lors du passage des données au NPU, il faut les transmettre au NPU selon le format d'entrée du modèle ONNX. Le NPU n'effectue aucun traitement/std ni conversion de la mise en page.

Si la configuration d'entrée requise par l'utilisateur est différente de la structure rknn_tensor_attr obtenue par l'interface de requête, la structure rknn_tensor_attr peut être modifiée en conséquence. Les types de données d'entrée modifiables actuellement pris en charge sont présentés au tableau 3-3. Attention particulière : si le type de données demandé est uint8 et que l'utilisateur souhaite passer dans les données flot32, la taille de la structure rknn_tensor_attr doit être modifiée à quatre fois la taille originale, et le type de données doit être modifié en RKNN_TENSOR_FLOAT32 . Après avoir modifié de cette façon, l'efficacité matérielle n'est plus optimale, et l'interface appelle en interne le CPU pour effectuer la conversion de type de données.

Tableau 3-3 Tableau de type de données modifiables à l'entrée

| Type d'utilisateur / type de modèle demandé | Bool | Int8 | flotteur16 | Int16 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () | Int64 |
| --- | --- | --- | --- | --- | --- | --- |
| Bool | Y |  |  |  |  |  |
| Int8 |  | Y |  |  |  |  |
| uint8 |  | Y | Y |  |  |  |
| flotteur32 |  | Y | Y |  |  |  |
| flotteur16 |  |  | Y |  |  |  |
| Int16 |  |  |  | Y |  |  |
| (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () |  |  |  |  | Y |  |
| Int64 |  |  |  |  |  | Y |

Produit :

Utilisez RKNN_QUERY_NATIVE_OUTPUT_ATTR pour interroger les attributs associés (note, pas RKNN_QUERY_OUTPUT_ATTR). Lorsque la mise en page demandée diffère, le post-traitement requis diffère également. Cette méthode interroge la mise en page et le type de sortie qui sont optimaux pour l'efficacité matérielle.

Lorsque la sortie est 4 dimensions et que l'utilisateur a besoin d'une sortie 4 dimensions dans la mise en page NHWC, RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR peut être utilisé pour interroger les attributs associés. De cette façon, une sortie dans la disposition NHWC peut être obtenue directement.

Les cas de sortie de rknn_query() sont les suivants:

a. Lorsque la mise en page est RKNN_TENSOR_NC1HWC2 , la sortie est généralement 4 dimensions et le type de données est float16/int8. Lorsque l'utilisateur a besoin de la mise en page NCHW, la conversion de NC1HWC2 en NCHW doit être effectuée de manière externe.

b. Lorsque la mise en page est RKNN_TENSOR_UNDEFINED , la sortie n'est généralement pas 4 dimensions et le type de données est float16/int8. L'utilisateur n'a pas besoin d'effectuer la conversion de la mise en page externe.

c. Lorsque la mise en page est RKNN_TENSOR_NCHW , la sortie est généralement 4 dimensions et le type de données est float16/int8. L'utilisateur n'a pas besoin d'effectuer la conversion de la mise en page externe.

d. Lorsque la mise en page est RKNN_TENSOR_NHWC , la sortie est généralement 4 dimensions et le type de données est float16/int8. Cette situation se produit généralement lorsque l'utilisateur appelle l'interface RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR pour interroger la mise en page.

Si la configuration de sortie requise par l'utilisateur est différente de la structure rknn_tensor_attr obtenue par l'interface de requête, la structure rknn_tensor_attr peut être modifiée en conséquence. Les informations de configuration modifiables sont présentées dans les tableaux 3-5 et 3-4. Attention particulière : si le type de données de sortie demandé est int8 et que l'utilisateur souhaite obtenir une sortie flot32, la taille de la structure rknn_tensor_attr doit être modifiée à quatre fois la taille originale, et le type de données doit être modifié à RKNN_TENSOR_FLOAT32 . Après avoir modifié de cette façon, l'efficacité matérielle n'est plus optimale, et l'interface appelle en interne le CPU pour effectuer la conversion de type de données.

Tableau 3-5 Tableau de type de données modifiables pour les produits

| Type d'utilisateur / type de modèle demandé | Bool | Int8 | flotteur16 | Int16 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () | Int64 |
| --- | --- | --- | --- | --- | --- | --- |
| Bool | Y |  |  |  |  |  |
| Int8 |  | Y |  |  |  |  |
| uint8 |  |  |  |  |  |  |
| flotteur32 |  | Y | Y |  |  |  |
| flotteur16 |  |  | Y |  |  |  |
| Int16 |  |  |  | Y |  |  |
| (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d)) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d) (d)) (c) (d) (d) ()) (c) (d) () () ()) () |  |  |  |  | Y |  |
| Int64 |  |  |  |  |  | Y |

Tableau 3-4 Tableau de type de présentation modifiable des produits

| Mise en page de l'utilisateur / mise en page du modèle demandé | NC1HWC2 | NCHW | NHWC | UNDEFINE |
| --- | --- | --- | --- | --- |
| NC1HWC2 | Y |  |  |  |
| NCHW | Y | Y |  |  |
| NHWC |  |  | Y |  |
| UNDEFINE |  |  |  | Y |

Les configurations de sortie NPU de l'interface à copie zéro prises en charge par RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B sont indiquées dans le tableau 3-6, et les configurations de sortie NPU de l'interface à copie zéro prises en charge par RV1106/RV1106B/RV1103/RV1103B sont indiquées dans le tableau 3-7.

Tableau 3-6 Configurations de sortie prises en charge par l'interface RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B à copie zéro NPU

| Type de modèle | Type de données de sortie | Dimensions des produits | Mise en page des produits pris en charge |
| --- | --- | --- | --- |
| modèle int8 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d)) (c) (d) (d)) (c) (d) (c) (d) (d)) (c) (d) (d) (d)) (d) (d)) (d) (d) (d) (d)) (d)) (d) (d)) (d) (d) (d))) (d))) (d) (d) (d) (d) (d) (d)) (d) (d)) | 4 dimensions | NCHW/NC1HWC2/NHWC |
| modèle int8 | (a) (b) (b) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (c) (d) (c) (c) (c) (d)) (c) (d) (d)) (c) (d) (c) (d) (d)) (c) (d) (d) (d)) (d) (d)) (d) (d) (d) (d)) (d)) (d) (d)) (d) (d) (d))) (d))) (d) (d) (d) (d) (d) (d)) (d) (d)) | Non-dimensionnel | UNDEFINE |
| modèle float16 | flotteur16/float32 | 4 dimensions | NCHW/NC1HWC2/NHWC |
| modèle float16 | flotteur16/float32 | Non-dimensionnel | UNDEFINE |

Tableau 3-7 Configurations de sortie prises en charge par l'interface de copie zéro RV1103/RV1103B/RV1106/RV1106B NPU

| Type de modèle | Type de données de sortie | Dimensions des produits | Mise en page des produits pris en charge |
| --- | --- | --- | --- |
| modèle int8 | la température de l'eau est inférieure à la température ambiante. | 4 dimensions | NCHW/NC1HWC2/NHWC |
| modèle int8 | la température de l'eau est inférieure à la température ambiante. | Non-dimensionnel | UNDEFINE |

rknn_create_mem

L'interface API à copie zéro utilise la structure rknn_tensor_memory, qui doit être créée et définie avant l'inférence, et les informations de mémoire dans la structure sont lues après l'inférence. Lorsqu'il n'est pas nécessaire de modifier la mise en page et le type de la configuration demandée par RKNN_QUERY_NATIVE_INPUT_ATTR et RKNN_QUERY_NATIVE_OUTPUT_ATTR , il suffit de créer la mémoire avec la configuration par défaut size_with_stride . Si la mise en page et le type correspondants ont été modifiés, la mémoire doit être créée selon la taille correspondante (par exemple, si le type de données de sortie est int8 et que l'utilisateur veut obtenir une sortie flot32, la taille doit être modifiée à quatre fois la taille originale).

rknn_set_io_mem

rknn_set_io_mem() est utilisé pour définir la structure rknn_tensor_mem contenant les informations de mémoire d'entrée/sortie du modèle. Comme pour rknn_init() , il n'a besoin d'être appelé qu'une fois au début, et rknn_run() peut être exécuté à plusieurs reprises.

{% endraw %}
