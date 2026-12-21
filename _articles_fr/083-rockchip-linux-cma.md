---
title: 'Rockchip Linux CMA: cadre de pilotage, mémoire réservée et débogage'
description: Configuration complète de la RMR, DTS, régions spécifiques à l'appareil, noeuds de débogueurs, diagramme de cadre et journaux de démarrage.
translation_key: 083-rockchip-linux-cma
slug: 083-rockchip-linux-cma
lang: fr
date: '2026-10-20'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- CMA
keywords: ArmSoM Rockchip Linux Linux linux cma
excerpt: Configuration complète de la RMR, DTS, régions spécifiques à l'appareil, noeuds de débogueurs, diagramme de cadre et journaux de démarrage.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux CMA: cadre de pilotage, mémoire réservée et débogage

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

Référence plate-forme pour l'adaptation de ArmSoM, traduit de la version chinoise V1.1.0. Portée de la source: RK3588 / RK3568 / RK3399 / RK3288 / RK3368 / RV1126 / PX30, Linux 4.4 / 4.19 / 5.10. Aucun PDF en anglais n'a été fourni; l'anglais, le russe et l'allemand traduisent pleinement la source chinoise. L'allemand réutilise les URLs d'image de l'article anglais. Aucune combinaison de ArmSoM, SDK/BSP ou pilote spécifique n'a été confirmée ou testée matériellement. Vérifiez la configuration actuelle de SoC, la mise en page de la mémoire de carte, SDK/BSP, la configuration du noyau et l'implémentation du pilote. Code, adresses, journaux et mesures sont des exemples de sources, et non des résultats d'essais ArmSoM.

[Notes de rédaction](/docs/rockchip-linux-cma/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

Le seul diagramme de cadre provient de la page 4 du PDF chinois; aucun original anglais n'existe.

| SoC source | Amande source |
| --- | --- |
| RK3588 / RK3568 / RK3399 / RK3288 / RK3368 / RV1126 / PX30 | Linux 4.4 / 4.19 / 5.10 |

<!-- Source CN PDF p.4, unit 0 -->

## 1. Cadre de pilotage CMA {#1-cma-driver-framework}

<!-- Source CN PDF p.4, unit 1 -->

![Cadre de pilotage CMA (PDF original chinois, page 4)](/docs/rockchip-linux-cma/assets/cn-p004-X37.webp)

*CMA driver framework (PDF original chinois, page 4)*

<!-- Source CN PDF p.4, unit 2 -->

Le pilote CMA a trois parties principales:

<!-- Source CN PDF p.4, unit 3 -->

1. `size@address`

<!-- Source CN PDF p.4, unit 4 -->

Les paramètres peuvent être fournis de trois façons, dans l'ordre de priorité source BSP `DTS > CMDLINE > DEFCONFIG`. Un noeud DTS valide détermine la configuration finale; sinon le pilote vérifie `cma=size@base` sur la ligne de commande, puis les quatre définitions macro mentionnées dans la discussion source defconfig.

<!-- Source CN PDF p.4, unit 5 -->

2. `reserved cma_areas[]`

<!-- Source CN PDF p.4, unit 6 -->

DTS peut configurer plusieurs nœuds CMA ; cmdline et defconfig ne peuvent définir que le noeud par défaut. Toutes les régions réservées sont stockées dans le `cma_areas[]` global.

<!-- Source CN PDF p.4, unit 7 -->

3. `active cma_area`

<!-- Source CN PDF p.4, unit 8 -->

Paramètre parsing et la finition de réservation de mémoire pendant le noyau `setup_arch`. L'activation est appelée par `core_initcall`, avant tous les pilotes. Il crée principalement la carte bitmap de zone CMA et ajoute des pages CMA au système de copains.

<!-- Source CN PDF p.5, unit 9 -->

## 2. Attribution de la mémoire réservée {#2-allocating-reserved-memory}

<!-- Source CN PDF p.5, unit 10 -->

### 2.1 Méthode 1: réserve 16MByte dans menuconfig {#21-method-1-reserve-16mbyte-through-menuconfig}

<!-- Source CN PDF p.5, unit 11 -->

```text
CONFIG_DMA_CMA=y
CONFIG_CMA_SIZE_MBYTES=16
CONFIG_CMA_SIZE_SEL_MBYTES=y
```

<!-- Source CN PDF p.5, unit 12 -->

### 2.2 Méthode 2: le nœud mémoire réservé au DTS {#22-method-2-the-dts-reserved-memory-node}

<!-- Source CN PDF p.5, unit 13 -->

Voir `Documentation/devicetree/bindings/reserved-memory/reserved-memory.txt`.

<!-- Source CN PDF p.5, unit 14 -->

```text
reserved-memory {
    #address-cells = <1>;
    #size-cells = <1>;
    ranges;

    /* global autoconfigured region for contiguous allocations */
    linux,cma {
        compatible = "shared-dma-pool";
        reusable;
        size = <0x1000000>;
        alignment = <0x2000>;
        linux,cma-default;
    };
};
```

<!-- Source CN PDF p.5, unit 15 -->

## 3. Mémoire spécifique à l'appareil {#3-allocating-device-specific-memory}

<!-- Source CN PDF p.5, unit 16 -->

Les méthodes ci-dessus attribuent une région de mémoire partagée par système. Les allocations répétées et les libertés par plusieurs appareils peuvent fragmenter. Certains périphériques ont besoin de blocs CMA contigus importants et peuvent dysfonctionnement si la fragmentation empêche l'attribution. Allouez une région séparée pour ces appareils.

<!-- Source CN PDF p.6, unit 17 -->

### 3.1 Méthode 1: une région distincte que le système peut emprunter {#31-method-1-a-separate-region-that-the-system-can-borrow}

<!-- Source CN PDF p.6, unit 18 -->

```text
reserved-memory {
    #address-cells = <1>;
    #size-cells = <1>;
    ranges;

    cma_region: region@88000000 {
        compatible = "shared-dma-pool";
        reusable;
        reg = <0x88000000 0x1800000>;
    };
};
```

<!-- Source CN PDF p.6, unit 19 -->

Assigner cette région à un appareil spécifique via `of_reserved_mem_device_init`.

<!-- Source CN PDF p.6, unit 20 -->

```text
#include <linux/of_reserved_mem.h>
static inline int of_reserved_mem_device_init(struct device *dev)
{
    return of_reserved_mem_device_init_by_idx(dev, dev->of_node, 0);
}
```

<!-- Source CN PDF p.6, unit 21 -->

### 3.2 Méthode 2: une région de blocs-membranes {#32-method-2-a-memblock-region}

<!-- Source CN PDF p.6, unit 22 -->

```text
reserved-memory {
    #address-cells = <1>;
    #size-cells = <1>;
    ranges;

    display_reserved: framebuffer@78000000 {
        reg = <0x78000000 0x800000>;
    };
};
```

<!-- Source CN PDF p.6, unit 23 -->

Inspectez l'allocation par `/sys/kernel/debug/memblock/reserved`.

<!-- Source CN PDF p.6, unit 24 -->

Les gammes de blocs-membranes affichées ont été fusionnées et consolidées.

<!-- Source CN PDF p.6, unit 25 -->

Cette allocation n'est pas gérée par la gestion de page du noyau. La source dit que les utilisateurs doivent créer une liste d'échelle -page, au besoin ; ce terme est conservé en attendant une clarification.

<!-- Source CN PDF p.6, unit 26 -->

```text
console:/sys/kernel/debug/cma # cat /sys/kernel/debug/memblock/reserved
    0: 0x60004000..0x60007fff
    1: 0x60100000..0x61404a07
    2: 0x62e00000..0x62eeffff
    3: 0x68300000..0x6830d07f
...
```

<!-- Source CN PDF p.7, unit 27 -->

## 4. Déboguage de la mémoire réservée {#4-debugging-reserved-memory}

<!-- Source CN PDF p.7, unit 28 -->

### 4.1 Interrupteurs de configuration de débogage CMA {#41-cma-debug-configuration-switches}

<!-- Source CN PDF p.7, unit 29 -->

```text
CONFIG_CMA_DEBUGFS=y #打开调试文件节点
CONFIG_CMA_DEBUG=y #打印CMA日志信息
```

Notes de configuration : `CONFIG_CMA_DEBUGFS=y` crée des nœuds de débogue; `CONFIG_CMA_DEBUG=y` imprime des journaux CMA.

<!-- Source CN PDF p.7, unit 30 -->

### 4.2 Nœuds de débogage CMA {#42-cma-debug-nodes}

<!-- Source CN PDF p.7, unit 31 -->

```text
console:/sys/kernel/debug/cma # ls
cma-region@8800 cma-reserved
console:/sys/kernel/debug/cma/cma-reserved # ls
alloc bitmap free order_per_bit used
base_pfn count maxchunk
```

<!-- Source CN PDF p.7, unit 32 -->

`alloc`: attribuer la mémoire de la région CMA actuelle, en pages.

<!-- Source CN PDF p.7, unit 33 -->

`bitmap`: état de répartition de chaque page; 1 moyen attribué, 0 signifie non alloué.

<!-- Source CN PDF p.7, unit 34 -->

`free`: mémoire de sortie dans la région CMA actuelle, en pages.

<!-- Source CN PDF p.7, unit 35 -->

`order_per_bit` : l'ordre du nombre de pages représentées par un bit.

<!-- Source CN PDF p.7, unit 36 -->

`used` : nombre de pages actuellement attribuées.

<!-- Source CN PDF p.7, unit 37 -->

`base_pfn` : numéro de cadre de page de la première page de la région actuelle de la RMR.

<!-- Source CN PDF p.7, unit 38 -->

`maxchunk` : le plus grand nombre de pages libres contiguës dans la région actuelle de la RMR.

<!-- Source CN PDF p.7, unit 39 -->

## 5. Messages de réservation de mémoire pendant le démarrage {#5-memory-reservation-messages-during-boot}

<!-- Source CN PDF p.7, unit 40 -->

```text
[ 0.000000] Booting Linux on physical CPU 0xf00
[ 0.000000] CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=10c5387d
[ 0.000000] CPU: div instructions available: patching division code
[ 0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[ 0.000000] OF: fdt: Machine model: Rockchip RK3126 bnd-d708 board
[ 0.000000] earlycon: uart8250 at MMIO32 0x20068000 (options '')
[ 0.000000] bootconsole [uart8250] enabled
[ 0.000000] Memory policy: Data cache writealloc
[ 0.000000] Reserved memory: created CMA memory pool at 0x88000000, size 24 MiB
[ 0.000000] OF: reserved mem: initialized node region@88000000, compatible id shared-dma-pool
[ 0.000000] cma: Reserved 16 MiB at 0x9f000000
[ 0.000000] On node 0 totalpages: 258560
[ 0.000000] Normal zone: 1728 pages used for memmap
[ 0.000000] Normal zone: 0 pages reserved
[ 0.000000] Normal zone: 193024 pages, LIFO batch:63
[ 0.000000] HighMem zone: 65536 pages, LIFO batch:15
[ 0.000000] psci: probing for conduit method from DT.
[ 0.000000] psci: PSCIv65535.65535 detected in firmware.
[ 0.000000] psci: Using standard PSCI v0.2 function IDs
[ 0.000000] psci: MIGRATE_INFO_TYPE not supported.
[ 0.000000] psci: SMC Calling Convention v1.0
[ 0.000000] percpu: Embedded 17 pages/cpu s38924 r8192 d22516 u69632
[ 0.000000] pcpu-alloc: s38924 r8192 d22516 u69632 alloc=17*4096
[ 0.000000] pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3
[ 0.000000] Built 1 zonelists, mobility grouping on. Total pages: 256832
[ 0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[ 0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[ 0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[ 0.000000] Memory: 960940K/1034240K available (11264K kernel code, 985K rwdata, 3180K rodata, 1024K init, 2104K bss, 32340K reserved, 40960K cma-reserved, 245024K highmem)
...
```

<!-- Source CN PDF p.8, unit 42 -->

Répartition réussie de la première région de l'AMC :

<!-- Source CN PDF p.8, unit 43 -->

```text
[ 0.000000] Reserved memory: created CMA memory pool at 0x88000000, size 24 MiB
[ 0.000000] OF: reserved mem: initialized node region@88000000, compatible id shared-dma-pool
```

<!-- Source CN PDF p.8, unit 44 -->

Affectation réussie de la deuxième région CMA (par défaut du système):

<!-- Source CN PDF p.8, unit 45 -->

```text
[ 0.000000] cma: Reserved 16 MiB at 0x9f000000
```

{% endraw %}
