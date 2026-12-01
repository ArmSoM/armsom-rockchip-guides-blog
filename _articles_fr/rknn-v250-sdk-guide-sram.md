---
title: RKNN2 SDK V2.5.0 · RK3588/RK3576 NPU SRAM
description: RKNN2 SDK V2.5.0 · RK3588/RK3576 NPU SRAM · Série complète de guides de développement
excerpt: RK3588/RK3576 NPU SRAM
translation_key: rknn-v250-sdk-guide-sram
slug: rknn-v250-sdk-guide-sram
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

**RKNN2 SDK V2.5.0 · 15/22**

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

**RK3588/RK3576 NPU SRAM**

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.5 SRRAM NPU RK3588/RK3576 {#415-rk3588rk3576-npu-sram}

RK3588 SOC contient 1MB de SRAM en interne, dont 956KB peut être utilisé par diverses IP sur le SOC. Il prend en charge l'allocation désignée pour RKNPU.

RK3576 SOC contient 512KB de SRAM en interne, dont 480KB peut être utilisé par diverses IP sur le SOC. Il prend en charge l'allocation désignée pour RKNPU.

SRAM peut aider les applications RKNPU à réduire la pression de bande passante DDR, mais il peut avoir un certain impact sur le temps d'inférence.

#### 4.1.5.1 EXIGENCES ENVIRONNEMENTALES DU RKNPU {#4151-rknpu-environmental-requirements}

##### 4.1.5.1.1 Exigences relatives à l'environnement de noyau {#41511-kernel-environment-requirements}

RKNPU pilote version&gt;=0,8.0

La configuration du noyau doit activer CONFIG_ROCKCHIP_RKNPU_SRAM=y

Le chemin de configuration du système Android est comme suit:

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_defconfig
```

Le chemin de configuration du système Linux est le suivant:

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_linux_defconfig
```

Le DTS correspondant du noyau doit être attribué à RKNPU à partir du système SRAM.

Abandonnez la taille requise de SRAM du système à RKNPU. La taille maximale qui peut être attribuée à RK3588 est 956KB, et la taille maximale qui peut être attribuée à RK3576 est 480KB, et la taille doit être alignée 4K.

Note : SRAM peut avoir été attribué à d'autres IPs du système par défaut, comme le module codec. Les zones SRAM attribuées à chaque IP ne peuvent pas se chevaucher, sinon il y aura confusion des données provoquée par la lecture et l'écriture simultanées.

Voici un exemple d'attribution de 956KB à RK3588 et 480KB à RK3576 pour RKNPU

RK3588:

```text
syssram: sram@ff001000 {
  compatible = "mmio-sram";
  reg = <0x0 0xff001000 0x0 0xef000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0xff001000 0xef000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu_sram@0 {
    reg = <0x0 0xef000>; // 956KB
  };
};
```

Montez le SRAM alloué au nœud RKNPU et modifiez le fichier dtsi comme indiqué ci-dessous:

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
rknpu: npu@fdab0000 {
  compatible = "rockchip,rk3588-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

RK3576:

```text
sram: sram@3ff88000 {
  compatible = "mmio-sram";
  reg = <0x0 0x3ff88000 0x0 0x78000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0x3ff88000 0x78000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu-sram@0 {
      reg = <0x0 0x78000>; // 480KB
  };
};
```

Montez le SRAM alloué au nœud RKNPU et modifiez le fichier dtsi comme indiqué ci-dessous:

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3576.dtsi
rknpu: npu@27700000 {
  compatible = "rockchip,rk3576-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

##### 4.1.5.1.2 Exigences de la version SDK RKNN {#41512-rknn-sdk-version-requirments}

RKNPU Library Runtime (librknnrt.so) version &gt;=1.6.0

#### 4.1.5.2 UTILISATION {#4152-usage}

Spécifiez RKNN_FLAG_ENABLE_SRAM dans le paramètre drapeaux de l'interface rknn_init() pour activer SRAM dans ce contexte.

Par exemple :

```text
ret = rknn_init(&ctx, rknn_model, size, RKNN_FLAG_ENABLE_SRAM, NULL);
```

Lorsque RKNN_FLAG_ENABLE_SRAM est réglé, le plus de mémoire possible sera alloué à partir de la SRAM disponible du système comme la mémoire de tension interne du modèle.

Remarque :

Lorsque SRAM est occupé par un certain contexte rknn, d'autres contextes rknn ne supportent pas la réutilisation de SRAM de ce segment. La fonction RKNN_FLAG_SHARE_SRAM de rknn_api.h n'a pas encore été implémentée.

Lorsqu'un certain contexte de rknn n'occupe pas tous les SRAM, le reste de ces SRAM peut être utilisé par d'autres contextes de rknn.

#### 4.1.5.3 DÉBUG {#4153-debug}

##### 4.1.5.3.1 Activer la requête SRAM {#41531-query-sram-enable}

Vérifiez si SRAM est activé par le journal du noyau de démarrage, qui contient la plage d'adresses et les informations de taille de SRAM spécifiée pour le RKNPU, comme indiqué ci-dessous:

```text
rk3588_s:/ # dmesg | grep rknpu -i
RKNPU fdab0000.npu: RKNPU: sram region: [0x00000000ff001000, 0x00000000ff0f0000), sram size: 0xef000
```

##### 4.1.5.3.2 Requête sur l'utilisation de la RAM {#41532-query-sram-usage}

L'utilisation de SRAM peut être interrogée par des nœuds

Voici un diagramme de BRAM inutilisé, chaque point représente la taille de 4K

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [................................]
[001] [................................]
[002] [................................]
[003] [................................]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 0, free: 978944
# Unit is Byte
```

Ce qui suit est un diagramme de bits après l'utilisation de 512KB SRAM

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [********************************]
[001] [********************************]
[002] [********************************]
[003] [********************************]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 524288, free: 454656
# Unit is Byte
```

##### 4.1.5.3.3 Requête de la taille de SRAM par l'intermédiaire de l'API RKNN {#41533-query-sram-size-through-rknn-api}

Interroger les informations de taille SRAM via l'interface RKNN_QUERY_MEM_SIZE de rknn_query()

```text
typedef struct _rknn_mem_size {
  uint32_t total_weight_size;
  uint32_t total_internal_size;
  uint64_t total_dma_allocated_size;
  uint32_t total_sram_size;
  uint32_t free_sram_size;
  uint32_t reserved[10];
} rknn_mem_size;
```

Parmi total_sram_size indique la taille totale de SRAM attribuée par le système à RKNPU, l'unité est Byte.

free_sram_size indique la taille de SRAM qui peut être utilisé par le RKNPU restant, unité est Byte

##### 4.1.5.3.4 Activation du modèle de requête SRAM {#41534-query-model-sram-occupancy}

Dans l'environnement de périphérique RKNPU, définissez les variables d'environnement suivantes avant d'exécuter l'application RKNN pour imprimer la prédiction d'utilisation SRAM:

```text
export RKNN_LOG_LEVEL=3
```

Occupation de la couche de SRAM interne, comme indiqué dans le journal suivant:

```text
---------------------------------------------------------------------------
Total allocated Internal SRAM Size: 524288, Addr: [0xff3e0000, 0xff460000)
---------------------------------------------------------------------------
---------------------------------------------------------------------+---------
-------------------------+-----------
ID User Tensor DataType OrigShape NativeShape |
[Start End) Size | SramHit
---------------------------------------------------------------------+---------
-------------------------+-----------
1 ConvRelu input0 INT8 (1,3,224,224) (1,1,224,224,3) |
0xff3b0000 0xff3d4c00 0x00024c00 | \
2 ConvRelu output2 INT8 (1,32,112,112) (1,2,112,112,16) |
0xff404c00 0xff466c00 0x00062000 | 0x0005b400
3 ConvRelu output4 INT8 (1,32,112,112) (1,4,112,112,16) |
0xff466c00 0xff52ac00 0x000c4000 | 0x00000000
4 ConvRelu output6 INT8 (1,64,112,112) (1,4,112,112,16) |
0xff52ac00*0xff5eec00 0x000c4000 | 0x00000000
5 ConvRelu output8 INT8 (1,64,56,56) (1,4,56,56,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
6 ConvRelu output10 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff411000 0xff473000 0x00062000 | 0x0004f000
7 ConvRelu output12 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff473000 0xff4d5000 0x00062000 | 0x00000000
8 ConvRelu output14 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff3e0000 0xff442000 0x00062000 | 0x00062000
9 ConvRelu output16 INT8 (1,128,28,28) (1,8,28,28,16) |
0xff442000 0xff45a800 0x00018800 | 0x00018800
10 ConvRelu output18 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
11 ConvRelu output20 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff411000 0xff442000 0x00031000 | 0x00031000
12 ConvRelu output22 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
13 ConvRelu output24 INT8 (1,256,14,14) (1,16,14,14,16) |
0xff411000 0xff41d400 0x0000c400 | 0x0000c400
14 ConvRelu output26 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
15 ConvRelu output28 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
16 ConvRelu output30 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
17 ConvRelu output32 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
18 ConvRelu output34 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
19 ConvRelu output36 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
20 ConvRelu output38 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
21 ConvRelu output40 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
22 ConvRelu output42 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
23 ConvRelu output44 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
24 ConvRelu output46 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
25 ConvRelu output48 INT8 (1,512,7,7) (1,33,7,7,16) |
0xff3f8800 0xff3ff000 0x00006800 | 0x00006800
26 ConvRelu output50 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3e0000 0xff3ed000 0x0000d000 | 0x0000d000
27 ConvRelu output52 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3ed000 0xff3fa000 0x0000d000 | 0x0000d000
28 AveragePool output54 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3e0000 0xff3ed000 0x0000d000 | 0x0000d000
29 Conv output55 INT8 (1,1024,1,1) (1,64,1,1,16) |
0xff3ed000 0xff3ed400 0x00000400 | 0x00000400
30 Softmax output56 INT8 (1,1000,1,1) (1,64,1,1,16) |
0xff3e0000 0xff3e0400 0x00000400 | 0x00000400
31 OutputOperator output57 FLOAT (1,1000,1,1) (1,1000,1,1) |
0xff3ae000 0xff3aefa0 0x00000fa0 | \
---------------------------------------------------------------------+---------
-------------------------+-----------
----------------------------------------
Total Weight Memory Size: 4260864
Total Internal Memory Size: 2157568
Predict Internal Memory RW Amount: 11068320
Predict Weight Memory RW Amount: 4260832
Predict SRAM Hit RW Amount: 6688768
----------------------------------------
```

Le bouton SRAM dans le graphique de texte ci-dessus est la taille SRAM occupée par le tenseur de couche actuel, ce qui signifie que par rapport à ne pas activer SRAM, la quantité de données de lecture et d'écriture de DDR correspondant à la taille sera enregistrée.

Prévoir SRAM Hit RW Le montant est la prédiction de lecture et d'écriture de l'ensemble du modèle SRAM, indiquant la quantité de données de lecture et d'écriture de DDR qui peuvent être enregistrées dans chaque image par rapport à SRAM non activé.

Remarque : les journaux d'environnement Linux sont redirigés vers le terminal, et les journaux d'environnement Android sont redirigés vers logcat.

{% endraw %}
