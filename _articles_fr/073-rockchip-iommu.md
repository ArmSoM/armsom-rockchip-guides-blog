---
title: 'Rockchip Linux IOMMU V1/V2 : tables de pages, mappage DMA et dépannage'
description: Base de référence chinoise V1.2.0 complète avec tables de pages V2, dumps RK3588, tas DMA/DRM/système et les 18 sections FAQ.
translation_key: 073-rockchip-iommu
slug: 073-rockchip-iommu
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- IOMMU
keywords: ArmSoM Rockchip rockchip iommu
excerpt: Base de référence chinoise V1.2.0 complète avec tables de pages V2, dumps RK3588, tas DMA/DRM/système et les 18 sections FAQ.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux IOMMU V1/V2 : tables de pages, mappage DMA et dépannage

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Référence de plate-forme pour l'adaptation des systèmes ArmSoM, basée sur la base de référence CN V1.2.0 ; Comparaison FR V1.0.1. Aucune combinaison de carte, SDK/BSP, noyau ou câblage n'a été validée matériellement ici. La portée des sources ci-dessous ne prétend pas que chaque carte ou noyau ArmSoM prend en charge ces fonctionnalités. Vérifiez le SoC exact, le schéma de la carte, le SDK/BSP, le pilote du noyau et le pinmux. Les commandes, correctifs, journaux et mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Par approbation de l'utilisateur, toutes les langues suivent le chinois V1.2.0, y compris les mises en page V2, les sauvegardes de pages RK3588, la cartographie du lourd système et la FAQ 5.9-5.18 manquant de EN V1.0.1. Les ajouts conservent les commentaires de la page source chinoise. Anglais/russe utilisent des originaux anglais correspondants pour les quatre chiffres communs; les deux chiffres V2 utilisent des originaux chinois parce qu'aucun équivalent anglais n'a été fourni. Les formules anglaises plus anciennes utilisent && où le chinois utilise &; la base utilise les caractères chinois, les deux variantes étant enregistrées dans les notes.

| SoC source | Portée du noyau source |
| --- | --- |
| ROCKCHIP | 4.4/4.19/5.10/6.1 |

IOMMU traduit les adresses virtuelles 32 bits en adresses physiques, fournit des bits d'autorisation de lecture/écriture et peut déclencher des interruptions de défaut de page et d'exception de bus.

[Notes éditoriales](/docs/rockchip-iommu/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, unit 0 -->

## 1. Structure de l ' OIMMU {#1-iommu-structure}

<!-- Source CN PDF p.4, unit 1 -->

Une structure de table de pages à deux niveaux est utilisée :

<!-- Source CN PDF p.4, unit 2 -->

![Structure de la table des pages à deux niveaux de l'OIMMU — source FR PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure1.webp)

*Structure de table de pages à deux niveaux IOMMU — source EN PDF p.6.*

<!-- Source CN PDF p.4, unit 3 -->

![Champs d'adresse virtuelle IOMMU 32 bits — source FR PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure2.webp)

*Champs d'adresse virtuelle IOMMU 32 bits — source EN PDF p.6.*

<!-- Source CN PDF p.4, unit 4 -->

L'adresse de 32 bits contient un décalage de table de premier niveau de 10 bits, un décalage de table de deuxième niveau de 10 bits et un décalage de 12 bits dans la page.

<!-- Source CN PDF p.4, unit 5 -->

Structure ETTD :

<!-- Source CN PDF p.4, unit 6 -->

![IOMMU V1 Mise en page des DTE — source FR PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure3.webp)

*Mise en page DTE IOMMU V1 — source EN PDF p.6.*

<!-- Source CN PDF p.4, unit 7 -->

Structure DTE V2 (source chinoise V1.2.0) :

<!-- Source CN PDF p.4, unit 8 -->

![IMMU V2 Mise en page des ECD — source CN PDF p.4](/docs/rockchip-iommu/assets/cn-p04-figure4.webp)

*Mise en page DTE IOMMU V2 — source CN PDF p.4.*

<!-- Source CN PDF p.4, unit 9 -->

bit0 : indique si la table de pages de niveau suivant existe.

<!-- Source CN PDF p.4, unit 10 -->

Structure du PTE :

<!-- Source CN PDF p.5, unit 11 -->

![IOMMU V1 Mise en page et autorisations des PTE — source FR PDF p.7](/docs/rockchip-iommu/assets/en-p07-figure1.webp)

*Mise en page et autorisations IOMMU V1 PTE — source EN PDF p.7.*

<!-- Source CN PDF p.5, unit 12 -->

bit0 : si la page physique existe.

<!-- Source CN PDF p.5, unit 13 -->

bit1 : autorisation de lecture.

<!-- Source CN PDF p.5, unit 14 -->

bit2 : autorisation d’écriture.

<!-- Source CN PDF p.5, unit 15 -->

Structure PTE V2 (source chinoise V1.2.0) :

<!-- Source CN PDF p.5, unit 16 -->

![IMMU V2 Mise en page des PTE — source CN PDF p.5](/docs/rockchip-iommu/assets/cn-p05-figure2.webp)

*Mise en page IOMMU V2 PTE — source CN PDF p.5.*

Le texte V1 précédent indique bit1=lecture et bit2=écriture, mais le diagramme V2 indique bit2=autorisation de lecture et bit1=autorisation d'écriture (bit0=page présente). Cette différence spécifique à la version est conservée exactement comme indiqué. N'appliquez pas les autorisations V1 à V2 sans vérifier le pilote/TRM correspondant ; aucune validation matérielle n'a été effectuée.

<!-- Source CN PDF p.5, unit 17 -->

## 2. Pilote IOMMU {#2-iommu-driver}

<!-- Source CN PDF p.5, unit 18 -->

### 2.1 Fichier du pilote {#21-driver-file}

<!-- Source CN PDF p.5, unit 19 -->

Emplacement du fichier du pilote :

<!-- Source CN PDF p.5, unit 20 -->

```text
drivers/iommu/rockchip-iommu.c
```

<!-- Source CN PDF p.5, unit 21 -->

### 2.2 Configuration du nœud DTS {#22-dts-node-configuration}

<!-- Source CN PDF p.5, unit 22 -->

Consultez `Documentation/devicetree/bindings/iommu/rockchip,iommu.txt` pour la configuration DTS. Les principaux paramètres sont décrits ci-après:

<!-- Source CN PDF p.5, unit 23 -->

`compatible = "rockchip,iommu";`

<!-- Source CN PDF p.5, unit 24 -->

`compatible = "rockchip,iommu-v2";` — V2, de la source chinoise V1.2.0.

<!-- Source CN PDF p.6, unit 25 -->

La source indique que la valeur compatible est partagée par les IOMMUs des appareils. Elle liste `interrupts = <GIC_SPI 119 IRQ_TYPE_LEVEL_HIGH 0>;` pour les interruptions d'exceptions telles que les défauts de page. Préservez cet exemple et vérifiez-le par rapport à la liaison DTS réelle; la source a à la fois V1 et V2 chaînes compatibles ci-dessus.

<!-- Source CN PDF p.6, unit 26 -->

`clocks = <&cru ACLK_VOP1>, <&cru HCLK_VOP1>;`

<!-- Source CN PDF p.6, unit 27 -->

`clock-names = "aclk", "hclk";` — IOMMU et les horloges principales partagées ; ces entrées permettent au pilote IOMMU de contrôler les horloges de manière indépendante.

<!-- Source CN PDF p.6, unit 28 -->

`power-domains = <&power RK3399_PD_VOPL>;` — active les opérations du domaine d'alimentation dans le pilote IOMMU.

<!-- Source CN PDF p.6, unit 29 -->

`iommu-cells = <0>;` — la source nécessite 0; voir iommu.txt. La `#` manquante dans cette orthographe source est conservée et indiquée dans les notes rédactionnelles.

<!-- Source CN PDF p.6, unit 30 -->

## 3. Utilisation de l'OIMMU {#3-using-iommu}

<!-- Source CN PDF p.6, unit 31 -->

Le pilote Rockchip IOMMU dépend du framework IOMMU :

<!-- Source CN PDF p.6, unit 32 -->

```text
drivers/iommu/iommu.c
```

<!-- Source CN PDF p.6, unit 33 -->

Il implémente principalement les rappels dans :

<!-- Source CN PDF p.6, unit 34 -->

```text
struct iommu_ops rk_iommu_ops
```

<!-- Source CN PDF p.6, unit 35 -->

Le maître invoque les API du framework pour faire fonctionner l'IOMMU, comme suit :

<!-- Source CN PDF p.6, unit 36 -->

**1. iommu joindre**

<!-- Source CN PDF p.6, unit 37 -->

```text
iommu_attach_device -> rk_iommu_attach_device /* enable iommu */
```

<!-- Source CN PDF p.6, unit 38 -->

**2. iommu détacher**

<!-- Source CN PDF p.6, unit 39 -->

```text
iommu_detach_device -> rk_iommu_detach_device /* disable iommu */
```

<!-- Source CN PDF p.6, unit 40 -->

**3. carte de l'iommu**

<!-- Source CN PDF p.6, unit 41 -->

```text
iommu_map -> rk_iommu_map
```

<!-- Source CN PDF p.6, unit 42 -->

Créer des tables de pages et des mappages entre adresses virtuelles et physiques. Activer la sortie dbg à l'intérieur de iommu_map pendant le débogage pour observer la mappage.

<!-- Source CN PDF p.6, unit 43 -->

**4. iommu démapper**

<!-- Source CN PDF p.6, unit 44 -->

```text
iommu_unmap -> rk_iommu_unmap
```

<!-- Source CN PDF p.7, unit 45 -->

Supprimez les mappages virtuels à physiques et l'espace d'adresse virtuelle libre. Activez la sortie dbg à l'intérieur de iommu_unmap pour observer le démappage.

<!-- Source CN PDF p.7, unit 46 -->

**5. allocation de domaine**

<!-- Source CN PDF p.7, unit 47 -->

```text
iommu_domain_alloc -> rk_iommu_domain_alloc
```

<!-- Source CN PDF p.7, unit 48 -->

Allouez l’adresse de base de la table de pages utilisée par attach/detach.

<!-- Source CN PDF p.7, unit 49 -->

**6. domaine gratuit**

<!-- Source CN PDF p.7, unit 50 -->

```text
iommu_domain_free -> rk_iommu_domain_free
```

<!-- Source CN PDF p.7, unit 51 -->

Espace de table de page gratuit.

<!-- Source CN PDF p.7, unit 52 -->

**7. Domptez les tableaux de pages IOMMU. Pour RK3399 vopl_iommu et l'adresse virtuelle VA=0x00001000, utilisez cette séquence. a. Obtenir la base de tableau de premier niveau DT:**

<!-- Source CN PDF p.7, unit 53 -->

```text
io -4 0xff8f3f00
```

<!-- Source CN PDF p.7, unit 54 -->

b. Calculer le décalage du tableau de premier niveau :

<!-- Source CN PDF p.7, unit 55 -->

```text
index1 = VA >> 22
```

<!-- Source CN PDF p.7, unit 56 -->

c. Calculer l'adresse physique de l'entrée de premier niveau DTE:

<!-- Source CN PDF p.7, unit 57 -->

```text
DTE = index1 * 4 + DT
```

<!-- Source CN PDF p.7, unit 58 -->

d. Obtenir la base de tableau de deuxième niveau PT:

<!-- Source CN PDF p.7, unit 59 -->

```text
PT = io -4 DTE
```

<!-- Source CN PDF p.7, unit 60 -->

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. Calculer le décalage entre le tableau de deuxième niveau :

<!-- Source CN PDF p.7, unit 61 -->

```text
index2 = VA & 0x3ff000
```

<!-- Source CN PDF p.7, unit 62 -->

F. Calculer l'adresse physique de l'entrée de deuxième niveau PTE:

<!-- Source CN PDF p.7, unit 63 -->

```text
PTE = index2 * 4 + PT
```

<!-- Source CN PDF p.7, unit 64 -->

g. Obtenir l'adresse physique PAGE, page:

<!-- Source CN PDF p.7, unit 65 -->

```text
page = io -4 PTE
```

<!-- Source CN PDF p.7, unit 66 -->

Les Calculer le décalage dans la page, le décalage:

<!-- Source CN PDF p.7, unit 67 -->

```text
offset = page + (VA & 0xfff)
```

<!-- Source CN PDF p.8, unit 68 -->

Les appels sources compensent l'adresse physique correspondant à l'adresse virtuelle 0x00001000; le maître peut y inspecter les données. Pour RK3588 vop_mmu avec VA=0x00001000, la source chinoise V1.2.0 ajoute la séquence suivante. a. Obtenir la base de tableau de premier niveau DT:

<!-- Source CN PDF p.8, unit 69 -->

```text
DT = io -4 0xfdd97e00
DT = ((DT & 0xf0) << 32) | ((DT & 0xf00) << 24) | (DT & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 71 -->

b. Calculer le décalage du tableau de premier niveau :

<!-- Source CN PDF p.8, unit 72 -->

```text
index1 = VA >> 22
```

<!-- Source CN PDF p.8, unit 73 -->

c. Calculer l'adresse physique DTE:

<!-- Source CN PDF p.8, unit 74 -->

```text
DTE = index1 * 4 + DT
```

<!-- Source CN PDF p.8, unit 75 -->

d. Obtenir la base de tableau de deuxième niveau PT:

<!-- Source CN PDF p.8, unit 76 -->

```text
PT = io -4 DTE
PT = ((PT & 0xf0) << 32) | ((PT & 0xf00) << 24) | (PT & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 78 -->

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. Calculer le décalage entre le tableau de deuxième niveau :

<!-- Source CN PDF p.8, unit 79 -->

```text
index2 = VA & 0x3ff000
```

<!-- Source CN PDF p.8, unit 80 -->

F. Calculer l'adresse physique PTE:

<!-- Source CN PDF p.8, unit 81 -->

```text
PTE = index2 * 4 + PT
```

<!-- Source CN PDF p.8, unit 82 -->

g. Obtenir une page d'adresse physique :

<!-- Source CN PDF p.8, unit 83 -->

```text
page = io -4 PTE
page = ((page & 0xf0) << 32) | ((page & 0xf00) << 24) | (page & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 85 -->

Les Calculer le décalage :

<!-- Source CN PDF p.8, unit 86 -->

```text
offset = page + (VA & 0xfff)
```

<!-- Source CN PDF p.8, unit 87 -->

Les appels source décalent l'adresse physique correspondant à VA=0x00001000 ; le maître peut l'utiliser pour inspecter les données. Les formules sont reproduites littéralement et n'ont pas été validées sur matériel.

<!-- Source CN PDF p.8, unit 88 -->

**8. cartographie DMA. un. Pour un appareil sans IOMMU :**

<!-- Source CN PDF p.9, unit 89 -->

```text
ARM32: dev->dma_ops = arm_dma_ops;
ARM64: dev->dma_ops = arm64_swiotlb_dma_ops;
```

<!-- Source CN PDF p.9, unit 90 -->

b. Pour un dispositif IOMMU :

<!-- Source CN PDF p.9, unit 91 -->

```text
ARM32: dev->dma_ops = iommu_ops;
ARM64: dev->dma_ops = iommu_dma_ops;
```

<!-- Source CN PDF p.9, unit 92 -->

Prendre dma_alloc_attrs comme exemple:

<!-- Source CN PDF p.9, unit 93 -->

**1. Pour un périphérique non IOMMU, le callback alloc dans le dma_ops de (a) attribue une mémoire physique contiguë et une adresse virtuelle du noyau.**

<!-- Source CN PDF p.9, unit 94 -->

**2. Pour un appareil IOMMU, alloc dans le dma_ops de (b) répartit la mémoire physique et invoque iommu_map à travers le cadre pour créer des tables de pages et des mappages virtuels à physiques. Il retourne l'adresse virtuelle initiale IOMMU et l'adresse virtuelle du noyau.**

<!-- Source CN PDF p.9, unit 95 -->

Une séquence d'utilisation minimale d'IOMMU :

<!-- Source CN PDF p.9, unit 96 -->

```text
1. domain = iommu_domain_alloc(&platform_bus_type);
2. iommu_map(domain, iova, paddr, size, prot)；
3. iommu_attach_device(domain, dev)；
4. master启动访问iommu
```

<!-- Source CN PDF p.9, unit 97 -->

L'OIMMU est un composant de base qui peut être intégré dans des atlocatateurs tels que les ions/drm. Dans ARM64 DRM, une séquence complète d'allocation et de cartographie du tampon IOMMU est :

<!-- Source CN PDF p.9, unit 98 -->

```text
rockchip_gem_alloc_buf ->
rockchip_gem_get_pages ->
rockchip_gem_iommu_map ->
iommu_map_sg ->
iommu_map
```

<!-- Source CN PDF p.9, unit 99 -->

Mappage IOMMU lors du passage d'un fd :

<!-- Source CN PDF p.9, unit 100 -->

Chemin DRM :

<!-- Source CN PDF p.9, unit 101 -->

```text
1. struct dma_buf *dmabuf = dma_buf_get(fd) ->
dma_buf_attach -> dma_buf_map_attachment ->
map_dma_buf -> drm_gem_map_dma_buf ->
dma_map_sg_attrs -> map_sg ->
__iommu_map_sg_attrs ->
iommu_dma_map_sg ->
iommu_map_sg ->
iommu_map
```

<!-- Source CN PDF p.9, unit 102 -->

Chemin du tas système :

<!-- Source CN PDF p.10, unit 103 -->

```text
2. struct dma_buf *dmabuf = dma_buf_get(fd) ->
dma_buf_attach -> dma_buf_map_attachment ->
map_dma_buf -> system_heap_map_dma_buf ->
dma_map_sgtable -> __dma_map_sg_attrs ->
map_sg -> iommu_dma_map_sg ->
iommu_map_sg_atomic ->
__iommu_map_sg ->
__iommu_map
```

<!-- Source CN PDF p.10, unit 104 -->

## 4. Configuration du noyau {#4-kernel-configuration}

<!-- Source CN PDF p.10, unit 105 -->

```text
Symbol: ROCKCHIP_IOMMU [=y]
Type : boolean
Prompt: Rockchip IOMMU Support
    Location:
        -> Device Drivers
            -> IOMMU Hardware Support (IOMMU_SUPPORT [=y])
    Defined at drivers/iommu/Kconfig:211
    Depends on: IOMMU_SUPPORT [=y] && (ARM || ARM64 [=y]) && (ARCH_ROCKCHIP [=y] ||
                COMPILE_TEST [=n])
    Selects: IOMMU_API [=y] && ARM_DMA_USE_IOMMU
```

<!-- Source CN PDF p.10, unit 106 -->

## 5. Questions fréquemment posées par l'OIMMU {#5-iommu-frequently-asked-questions}

<!-- Source CN PDF p.10, unit 107 -->

### 5.1 Interruption en cas de défaut de page {#51-page-fault-interrupt}

<!-- Source CN PDF p.10, unit 108 -->

Une interruption de défaut de page signifie que l'adresse virtuelle actuellement consultée n'a pas de mappage correspondant. Trois cas se sont produits chez les maîtres : accès à une adresse non mappée, accès hors limites ou démarrage de l'accès avant le mappage.

<!-- Source CN PDF p.10, unit 109 -->

### 5.2 Échec de l'activation et du décrochage de l'IOMMU {#52-iommu-enable-stall-failure}

<!-- Source CN PDF p.10, unit 110 -->

Un défaut de page IOMMU s'est peut-être déjà produit et le maître continue d'accéder sans le gérer ; inspectez le journal.

<!-- Source CN PDF p.10, unit 111 -->

Une gestion incorrecte de l'horloge est une autre possibilité. Gardez temporairement PD et CLK activés pour exclure ces causes.

<!-- Source CN PDF p.11, unit 112 -->

### 5.3 Registres IOMMU inaccessibles {#53-inaccessible-iommu-registers}

<!-- Source CN PDF p.11, unit 113 -->

La manipulation du domaine de puissance du maître peut utiliser pm_runtime_get_sync/pm_runtime_put_sync incorrectement, en accédant aux registres IOMMU avant de permettre le domaine de puissance IOMMU.

<!-- Source CN PDF p.11, unit 114 -->

### 5.4 Interruptions IOMMU continues {#54-continuous-iommu-interrupts}

<!-- Source CN PDF p.11, unit 115 -->

Le numéro d'interruption dans DTS est peut-être erroné.

<!-- Source CN PDF p.11, unit 116 -->

Le maître peut accéder en permanence à l'IOVA non mappé ; cela accompagne souvent les échecs d’affichage.

<!-- Source CN PDF p.11, unit 117 -->

### 5.5 Scintillement de l'affichage du temps de démarrage {#55-boot-time-display-flicker}

<!-- Source CN PDF p.11, unit 118 -->

L'activation d'IOMMU pendant l'affichage de VOP peut perturber la récupération des données. Sur les puces sans commutation effective de trame, attendez que VOP ne récupère plus avant d'activer IOMMU.

<!-- Source CN PDF p.11, unit 119 -->

### 5.6 Registres IOMMU anormaux {#56-abnormal-iommu-registers}

<!-- Source CN PDF p.11, unit 120 -->

Les accès maître hors limites aux registres IOMMU peuvent provoquer ce problème.

<!-- Source CN PDF p.11, unit 121 -->

La réinitialisation de l’intégralité de l’adresse IP principale réinitialise également IOMMU, car IOMMU est intégré à cette adresse IP.

<!-- Source CN PDF p.11, unit 122 -->

Après une réinitialisation générale, restaurez la configuration du registre IOMMU.

<!-- Source CN PDF p.11, unit 123 -->

### 5.7 Intégration de liaison de périphérique IOMMU {#57-iommu-device-link-integration}

<!-- Source CN PDF p.11, unit 124 -->

Le contrôle du domaine de puissance est remis au maître; assurer l'utilisation correcte de pm_runtime_get/pm_runtime_put.

<!-- Source CN PDF p.11, unit 125 -->

Appeler pm_runtime_get dans le maître permet IOMMU.

<!-- Source CN PDF p.11, unit 126 -->

Appeler pm_runtime_put dans le maître désactive IOMMU.

<!-- Source CN PDF p.11, unit 127 -->

### 5.8 Maintenance des tables de pages {#58-page-table-maintenance}

<!-- Source CN PDF p.11, unit 128 -->

En ARM32, les maîtres partageant IOMMU, comme vepu et vdpu, ont besoin de tables de pages séparées et doivent joindre le tableau approprié avant chaque accès. ARM64 partage des tables de pages, ainsi la fixation répétée est inutile.

<!-- Source CN PDF p.11, unit 129 -->

### 5.9 Échec de réinitialisation à une fréquence d'horloge élevée {#59-reset-failure-at-high-clock-frequency}

<!-- Source CN PDF p.11, unit 130 -->

RK3288 tests de stress de redémarrage peuvent déclencher des défauts de page VOP. Si VOP est dépassé, la réinitialisation de force de VOP IOMMU peut échouer. La solution de rechange source est de sauter la réinitialisation de force lors de l'attachement de VOP IOMMU.

<!-- Source CN PDF p.12, unit 131 -->

### 5.10 VOP IMMU non lisible sur RK3128/RK3126 {#510-unreadable-vop-iommu-on-rk3128rk3126}

<!-- Source CN PDF p.12, unit 132 -->

Les registres VOP IOMMU de ces puces ne peuvent pas être lus. Ajoutez cette solution à la configuration VOP IOMMU DTS :

<!-- Source CN PDF p.12, unit 133 -->

```text
rockchip,skip-mmu-read
```

<!-- Source CN PDF p.12, unit 134 -->

Le pilote ignore les lectures pertinentes ; son indicateur est iommu->skip_read.

<!-- Source CN PDF p.12, unit 135 -->

### 5.11 Opération de réinitialisation {#511-reset-operation}

<!-- Source CN PDF p.12, unit 136 -->

Après avoir réinitialisé IOMMU, son registre de statut ne peut pas confirmer l'achèvement même si la remise à zéro a été réussie. Ajoutez cette solution au nœud DTS IOMMU de l'ISP :

<!-- Source CN PDF p.12, unit 137 -->

```text
rockchip,disable-mmu-reset
```

<!-- Source CN PDF p.12, unit 138 -->

Cela ignore la réinitialisation du ISP IOMMU ; l'indicateur du pilote est iommu->reset_disabled.

<!-- Source CN PDF p.12, unit 139 -->

### 5.12 S'assurer que les commandes d'écriture prennent effet {#512-ensuring-write-commands-take-effect}

<!-- Source CN PDF p.12, unit 140 -->

La source nomme RK1126 et RV1109 rkvenc IOMMU comme étant susceptibles de perdre des commandes d'écriture ; répétez l'écriture plusieurs fois pour éviter cela. RK1126 est conservé tel qu'écrit et nécessite une vérification.

<!-- Source CN PDF p.12, unit 141 -->

### 5.13 Désactiver l'attachement automatique VOP IOMMU {#513-disable-automatic-vop-iommu-attach}

<!-- Source CN PDF p.12, unit 142 -->

À partir du noyau 4.19, VOP attache explicitement IOMMU plutôt que de s'attacher automatiquement lorsque le nœud de périphérique est enregistré, évitant ainsi les problèmes d'affichage lors du transfert de l'U-Boot au noyau.

<!-- Source CN PDF p.12, unit 143 -->

### 5.14 Perte de performances due au rinçage IOMMU TLB {#514-performance-loss-from-iommu-tlb-flushing}

<!-- Source CN PDF p.12, unit 144 -->

Le mappage nécessite des vidages TLB. Les tampons fragmentés peuvent provoquer de nombreux vidages et réduire les performances ; ajoutez un indicateur pour que le TLB ne soit vidé qu'une seule fois.

<!-- Source CN PDF p.12, unit 145 -->

### 5.15 Mappage un à un pour VOP IOMMU {#515-one-to-one-mapping-for-vop-iommu}

<!-- Source CN PDF p.12, unit 146 -->

Le mappage un-à-un évite les erreurs d'affichage causées par l'attente de mises à jour effectives lors de la transition U-Boot/noyau. Par exemple, le RK356X possède plus de maîtres que d'IOMMU, il n'est donc pas possible d'attendre des mises à jour efficaces pour les trames ; la cartographie de l’identité évite ce problème.

<!-- Source CN PDF p.13, unit 147 -->

### 5.16 Un maître avec deux IOMMU {#516-one-master-with-two-iommus}

<!-- Source CN PDF p.13, unit 148 -->

Sauf exigences particulières, optimisez le pilote principal afin que les deux IOMMU utilisent la même table de pages.

<!-- Source CN PDF p.13, unit 149 -->

Le pilote IOMMU le plus récent de la source partage automatiquement la même table de pages sur plusieurs IOMMU d'un maître ; aucune intervention du maître-pilote n'est nécessaire.

<!-- Source CN PDF p.13, unit 150 -->

### 5.17 Commutation PX30 H.264/H.265 {#517-px30-h264h265-switching}

<!-- Source CN PDF p.13, unit 151 -->

Utilisez cet ordre de commutation :

<!-- Source CN PDF p.13, unit 152 -->

1. Assurez-vous que toutes les horloges sont activées.
2. Assurez-vous que tous les domaines d’alimentation sont activés.
3. Désactivez tous les IOMMU.
4. Changez GRF.
5. Activez l'IOMMU actuel.

<!-- Source CN PDF p.13, unit 157 -->

### 5.18 Pannes de fonctionnement simultané du RK3368 VPU et HEVC {#518-rk3368-vpu-and-hevc-simultaneous-operation-failures}

<!-- Source CN PDF p.13, unit 158 -->

RK3368 VPU et HEVC partagent un TLB IOMMU. Sérialisez les opérations TLB, et donc les opérations de mappage, pour éviter les échecs.

{% endraw %}
