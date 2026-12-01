---
title: 'Rockchip Linux メモリのデバッグ: meminfo、slab、memblock、Pressure'
description: メモリ診断コマンド、カーネル コード、出力ログ、およびフィールド定義を完了し、ソースの不整合にフラグを立てます。
translation_key: 085-rockchip-linux-meminfo
slug: 085-rockchip-linux-meminfo
lang: ja
date: '2026-10-20'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linuxメモリ
keywords: ArmSoM Rockchip Linux linux meminfo
excerpt: メモリ診断コマンド、カーネル コード、出力ログ、およびフィールド定義を完了し、ソースの不整合にフラグを立てます。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux メモリのデバッグ: meminfo、slab、memblock、Pressure

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

ArmSoM を適応させるためのプラットフォーム リファレンス。中国語 V1.0.0 から翻訳されています。ソース範囲: ARM、Linux 4.19。英語の PDF は提供されていませんでした。英語、ロシア語、ドイツ語は中国語のソースを完全に翻訳しています。ドイツ語は英語の記事の画像 URL を再利用します。特定の ArmSoM ボード、SDK/BSP、またはドライバーの組み合わせは確認されておらず、ハードウェア テストも行われていません。実際の SoC、ボードのメモリ レイアウト、SDK/BSP、カーネル構成、ドライバーの実装を確認します。コード、アドレス、ログ、測定値はソース例であり、ArmSoM テスト結果ではありません。

[編集メモ](/docs/rockchip-linux-meminfo/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

このソースは、メモリ、使用状況、予約のLinuxコマンドをカバーしています。技術的な図は含まません。sysrq や drop_caches の変更実行時の状態を記述するコマンド。これらは、編集中に例を保存し、実行されていない。 `echo x` の x は、コピーする数値ではなく、ソースプレースホルダーです。

| ソースSoC | ソースカーネル |
| --- | --- |
| ARM | Linux 4.19 |

<!-- Source CN PDF p.3, unit 0 -->

## 1. . メモリ情報全般 {#1-total-memory-information}

<!-- Source CN PDF p.3, unit 1 -->

### 1.1 メモリ情報 {#11-meminfo}

<!-- Source CN PDF p.3, unit 2 -->

```text
cat /proc/meminfo
```

<!-- Source CN PDF p.3, unit 3 -->

```text
MemTotal: 1497696 kB
MemFree: 590524 kB
MemAvailable: 773252 kB
Buffers: 768 kB
Cached: 216892 kB
SwapCached: 14204 kB
Active: 260884 kB
Inactive: 176744 kB
Active(anon): 120620 kB
Inactive(anon): 106688 kB
Active(file): 140264 kB
Inactive(file): 70056 kB
Unevictable: 3224 kB
Mlocked: 3224 kB
SwapTotal: 748844 kB
SwapFree: 346156 kB
Dirty: 776 kB
Writeback: 0 kB
AnonPages: 220804 kB
Mapped: 194276 kB
Shmem: 4968 kB
KReclaimable: 43900 kB
Slab: 111060 kB
SReclaimable: 40648 kB
SUnreclaim: 70412 kB
KernelStack: 18496 kB
PageTables: 42096 kB
NFS_Unstable: 0 kB
Bounce: 0 kB
WritebackTmp: 0 kB
CommitLimit: 1497692 kB
Committed_AS: 41751048 kB
VmallocTotal: 263061440 kB
VmallocUsed: 30368 kB
VmallocChunk: 0 kB
Percpu: 2528 kB
CmaTotal: 532480 kB
CmaFree: 0 kB
```

<!-- Source CN PDF p.4, unit 5 -->

`MemTotal = MemFree + Buffers + Cached`

編集上の警告: これはソース方程式です。その例の数はそれを満たしていません。それは一般的な記憶の同一性ではありません。ソースは黙って修正されていません。

<!-- Source CN PDF p.4, unit 6 -->

`SwapTotal`/`SwapFree`: ソースによると、スワップは有効であり、システム スクリプトの `swap` コマンドによって割り当てられています。このコマンド名はソース固有であり、BSP 検証が必要です。

<!-- Source CN PDF p.4, unit 7 -->

スワップ パーティションは、ストレージ上の特別な領域です。物理メモリが不十分な場合、オペレーティング システムは、プログラムを実行するためにメモリを解放するために、一時的に未使用のデータを物理メモリに移動します。

<!-- Source CN PDF p.4, unit 8 -->

スラブは現在のスラブ使用量をレポートします: 再生可能 `SReclaimable` と再生不可能 `SUnreclaim`。過度の増加はメモリ リークを示している可能性があります。

<!-- Source CN PDF p.4, unit 9 -->

Vmalloc: `VmallocTotal` は合計サイズ、`VmallocUsed` は使用サイズです。

<!-- Source CN PDF p.4, unit 10 -->

CMA: `CmaTotal` は合計サイズ、`CmaFree` はフリーサイズです。

<!-- Source CN PDF p.4, unit 11 -->

システムによって借用された CMA ページも使用済みとしてカウントされ、`CmaFree` が減ります。

<!-- Source CN PDF p.4, unit 12 -->

### 1.2 sysrqトリガー {#12-sysrq-trigger}

<!-- Source CN PDF p.4, unit 13 -->

```text
echo m > /proc/sysrq-trigger
```

<!-- Source CN PDF p.4, unit 14 -->

```text
Mem-Info:
active_anon:43194 inactive_anon:26284 isolated_anon:0
 active_file:35286 inactive_file:17959 isolated_file:0
 unevictable:806 dirty:0 writeback:0 unstable:0
 slab_reclaimable:10164 slab_unreclaimable:17630
 mapped:48836 shmem:1280 pagetables:10550 bounce:0
 free:134653 free_pcp:717 free_cma:0
Node 0 active_anon:172776kB inactive_anon:105136kB active_file:141144kB
inactive_file:71836kB unevictable:3224kB isolated(anon):0kB
isolated(file):0kB mapped:195344kB dirty:0kB writeback:0kB shmeo
DMA32 free:538612kB min:4884kB low:24024kB high:25520kB active_anon:172776kB
inactive_anon:105136kB active_file:141144kB inactive_file:71836kB
unevictable:3224kB writepending:0kB present:2095104kB
lowmem_reserve[]: 0 0 0
DMA32: 13625*4kB (UEH) 12210*8kB (UEH) 8286*16kB (UMEH) 4151*32kB (UMEH)
1157*64kB (UMEH) 223*128kB (UM) 46*256kB (U) 9*512kB (U) 2*1024kB (U)
0*2048kB 0*4096kB = 538612kB
58687 total pagecache pages
3564 pages in swap cache
Swap cache stats: add 155134, delete 151579, find 11930/52536
Free swap = 346412kB
Total swap = 748844kB
523776 pages RAM
0 pages HighMem/MovableOnly
149352 pages reserved
133120 pages cma reserved
```

<!-- Source CN PDF p.5, unit 16 -->

## 2. . カーネルメモリ情報 {#2-kernel-memory-information}

<!-- Source CN PDF p.5, unit 17 -->

### 2.1 スラブ {#21-slab}

<!-- Source CN PDF p.5, unit 18 -->

このカーネル割り当てデバッグ インターフェイスに対して 2 つのビルド構成マクロを有効にします。

<!-- Source CN PDF p.5, unit 19 -->

```text
CONFIG_SLUB_SYSFS=y
CONFIG_SLUB_DEBUG=y
```

<!-- Source CN PDF p.5, unit 20 -->

スラブの合計サイズを計算するコマンド:

<!-- Source CN PDF p.5, unit 21 -->

```text
echo `cat /proc/slabinfo |awk 'BEGIN{sum=0;}{sum=sum+$3*$4;}END{print sum/1024/1024}'` MB
```

<!-- Source CN PDF p.5, unit 22 -->

#### 2.1.1 kernfs_node_cache {#211-kernfs_node_cache}

<!-- Source CN PDF p.5, unit 23 -->

ソース例では、kernfs の使用量が 2.5M、655 ページ = 2.55859375 MB であると報告しています。

<!-- Source CN PDF p.5, unit 24 -->

```text
[root@RV1126_RV1109:/]# cat /proc/slabinfo |grep kernfs_node_cache
kernfs_node_cache 18319 18340 144 28 1 : tunables 0 0 0 :
slabdata 655 655 0
```

<!-- Source CN PDF p.5, unit 25 -->

コードの場所: `fs/kernfs/mount.c`。

<!-- Source CN PDF p.5, unit 26 -->

```text
void __init kernfs_init(void)
{

    /*
     * the slab is freed in RCU context, so kernfs_find_and_get_node_by_ino
     * can access the slab lock free. This could introduce stale nodes,
     * please see how kernfs_find_and_get_node_by_ino filters out stale
     * nodes.
     */
    kernfs_node_cache = kmem_cache_create("kernfs_node_cache",
                          sizeof(struct kernfs_node),
                          0,
                          SLAB_PANIC | SLAB_TYPESAFE_BY_RCU,
                          NULL);
}
```

<!-- Source CN PDF p.6, unit 28 -->

#### 2.1.2 inode_cache {#212-inode_cache}

<!-- Source CN PDF p.6, unit 29 -->

情報源によると、inode キャッシュは 3.2M、つまり 816 ページ = 3.1875 MB を使用するとのことです。以下のログには、代わりに 317 個のスラブが示されています。この不一致は検証のために保持されます。

<!-- Source CN PDF p.6, unit 30 -->

```text
[root@RV1126_RV1109:/]# cat /proc/slabinfo |grep inode_cache
inode_cache 6282 6340 408 20 2 : tunables 0 0 0 :
slabdata 317 317 0
```

<!-- Source CN PDF p.6, unit 31 -->

コードの場所: `fs/inode.c`。

<!-- Source CN PDF p.6, unit 32 -->

```text
void __init inode_init(void)
{
    /* inode slab cache */
    inode_cachep = kmem_cache_create("inode_cache",
                     sizeof(struct inode),
                     0,
                     (SLAB_RECLAIM_ACCOUNT|SLAB_PANIC|
                     SLAB_MEM_SPREAD|SLAB_ACCOUNT),
                     init_once);
}
```

<!-- Source CN PDF p.6, unit 33 -->

### 2.2 メンブロック {#22-memblock}

<!-- Source CN PDF p.6, unit 34 -->

このインターフェイスは、システム予約メモリをデバッグします。ビルド構成の bootargs に `memblock=debug` を追加します。

<!-- Source CN PDF p.6, unit 35 -->

```text
chosen {
    bootargs = "earlycon=uart8250,mmio32,0xff570000 console=ttyFIQ0 memblock=debug";
};
```

<!-- Source CN PDF p.7, unit 36 -->

```text
[ 0.000000] MEMBLOCK configuration:
[ 0.000000] memory size = 0x3fdb8000 reserved size = 0x11706eb8
[ 0.000000] memory.cnt = 0x2
[ 0.000000] memory[0x0] [0x00000000-0x083fffff], 0x08400000 bytes flags: 0x0
[ 0.000000] memory[0x1] [0x08648000-0x3fffffff], 0x379b8000 bytes flags: 0x0
[ 0.000000] reserved.cnt = 0x7
[ 0.000000] reserved[0x0] [0x00004000-0x00007fff], 0x00004000 bytes flags: 0x0
[ 0.000000] reserved[0x1] [0x00100000-0x00e32b2f], 0x00d32b30 bytes flags: 0x0
[ 0.000000] reserved[0x2] [0x08000000-0x080fffff], 0x00100000 bytes flags: 0x0
[ 0.000000] reserved[0x3] [0x08300000-0x08318fff], 0x00019000 bytes flags: 0x0
[ 0.000000] reserved[0x4] [0x2dc00000-0x3dbfffff], 0x10000000 bytes flags: 0x0 CMA
[ 0.000000] reserved[0x5] [0x3df00000-0x3dfb7387], 0x000b7388 bytes flags: 0x0
[ 0.000000] reserved[0x6] [0x3f800000-0x3fffffff], 0x00800000 bytes flags: 0x0 CMA
```

<!-- Source CN PDF p.7, unit 37 -->

より大きな予約には、initrd (ルートのロードに使用) およびノード memmap (メモリ ページの管理に使用) が含まれます。

<!-- Source CN PDF p.7, unit 38 -->

initrd は 13MB を予約します。

<!-- Source CN PDF p.7, unit 39 -->

```text
void __init arm_memblock_init(const struct machine_desc *mdesc)
{
    arm_initrd_init();
}
```

<!-- Source CN PDF p.7, unit 40 -->

ノード memmap は 8MB を予約します。

<!-- Source CN PDF p.7, unit 41 -->

```text
[ 0.000000] On node 0 totalpages: 262006
[ 0.000000] memblock_reserve: [0x3ef75000-0x3f774fff]
memblock_virt_alloc_internal+0x108/0x1a4
[ 0.000000] alloc_node_mem_map: node 0, pgdat b0d4bd00, node_mem_map eef75000
[ 0.000000] Normal zone: 2048 pages used for memmap
[ 0.000000] Normal zone: 0 pages reserved
[ 0.000000] Normal zone: 262006 pages, LIFO batch:63
```

<!-- Source CN PDF p.7, unit 42 -->

起動時に印刷されるデバイス メモリ レイアウト:

<!-- Source CN PDF p.8, unit 43 -->

```text
[ 0.000000] Virtual kernel memory layout:
[ 0.000000] vector : 0xffff0000 - 0xffff1000 ( 4 kB)
[ 0.000000] fixmap : 0xffc00000 - 0xfff00000 (3072 kB)
[ 0.000000] vmalloc : 0xf0800000 - 0xff800000 ( 240 MB)
[ 0.000000] lowmem : 0xb0000000 - 0xf0000000 (1024 MB)
[ 0.000000] pkmap : 0xafe00000 - 0xb0000000 ( 2 MB)
[ 0.000000] modules : 0xaf000000 - 0xafe00000 ( 14 MB)
[ 0.000000] .text : 0x(ptrval) - 0x(ptrval) (9184 kB)
[ 0.000000] .init : 0x(ptrval) - 0x(ptrval) (1024 kB)
[ 0.000000] .data : 0x(ptrval) - 0x(ptrval) ( 332 kB)
[ 0.000000] .bss : 0x(ptrval) - 0x(ptrval) ( 896 kB)
```

<!-- Source CN PDF p.8, unit 44 -->

```text
[ 0.000000] Memory: 752320K/1048024K available (8192K kernel code, 331K rwdata, 1900K rodata, 1024K init, 895K bss, 25368K reserved, 270336K cma-reserved, 0K highmem)
```

<!-- Source CN PDF p.8, unit 45 -->

`752320K`: 使用可能な空きページ メモリ、`nr_free_pages() << (PAGE_SHIFT - 10)`。

<!-- Source CN PDF p.8, unit 46 -->

`1048024K`: 可視物理メモリの合計、`physpages << (PAGE_SHIFT - 10)`。

<!-- Source CN PDF p.8, unit 47 -->

`kernel code`: カーネルコード、`codesize = _etext - _stext`。

<!-- Source CN PDF p.8, unit 48 -->

`rwdata`: データの読み取り/書き込み、`datasize = _edata - _sdata`。

<!-- Source CN PDF p.8, unit 49 -->

`rodata`: 読み取り専用データ、`rosize = __end_rodata - __start_rodata`。

<!-- Source CN PDF p.8, unit 50 -->

`init`: `init_data_size = __init_end - __init_begin` に `init_code_size = _einittext - _sinittext` を加えます。

<!-- Source CN PDF p.8, unit 51 -->

`bss`: 初期化されていないグローバル変数、`bss_size = __bss_stop - __bss_start`。

<!-- Source CN PDF p.8, unit 52 -->

`reserved`: memblock によって予約されたメモリ、`physpages - totalram_pages - totalcma_pages`。

<!-- Source CN PDF p.8, unit 53 -->

`cma-reserved`: CMA 予約メモリ、`totalcma_pages`。

<!-- Source CN PDF p.8, unit 54 -->

```text
[ 0.000000] Reserved memory: created CMA memory pool at 0x3f800000, size 8 MiB
[ 0.000000] OF: reserved mem: initialized node linux,cma, compatible id shared-dma-pool
[ 0.000000] Reserved memory: created CMA memory pool at 0x2dc00000, size 256 MiB
[ 0.000000] OF: reserved mem: initialized node isp, compatible id shared-dma-pool
```

<!-- Source CN PDF p.8, unit 55 -->

#### 2.2.1 メモリ {#221-memory}

<!-- Source CN PDF p.8, unit 56 -->

カーネルは複数のメモリ ブロックをサポートします。 Rockchip プラットフォームは、カーネルに入る前に特別な目的でメモリを使用します。たとえば、OPTEE/ATF コードは 132M ～ 135M に配置する必要があります。以下の `0x248000` ブロックは、ソース例の OPTEE コードを保存します。

<!-- Source CN PDF p.8, unit 57 -->

```text
[root@RV1126_RV1109:/]# cat /sys/kernel/debug/memblock/memory
   0: 0x00000000..0x083fffff
   1: 0x08648000..0x3fffffff
```

<!-- Source CN PDF p.9, unit 58 -->

#### 2.2.2 予約済み {#222-reserved}

<!-- Source CN PDF p.9, unit 59 -->

```text
[root@RV1126_RV1109:/]# cat /sys/kernel/debug/memblock/reserved
   0: 0x00004000..0x00007fff
   1: 0x00100000..0x00e32b2f
   2: 0x08000000..0x080fffff
   3: 0x08300000..0x08318fff
   4: 0x083ff000..0x083fffff
   5: 0x2dc00000..0x3dbfffff
   6: 0x3df00000..0x3dfb7387
   7: 0x3ee41000..0x3ef3cfff
   8: 0x3ef3f480..0x3ef3f4f7
   9: 0x3ef3f500..0x3ef3f803
  10: 0x3ef3f834..0x3f7fefff
  11: 0x3f7ff040..0x3f7ff384
  12: 0x3f7ff3c0..0x3f7ff3fb
  13: 0x3f7ff400..0x3f7ff583
  14: 0x3f7ff5c0..0x3f7ff784
  15: 0x3f7ff7c0..0x3f7ff837
  16: 0x3f7ff840..0x3f7ff84f
  17: 0x3f7ff880..0x3f7ff88f
  18: 0x3f7ff8c0..0x3f7ff8c3
  19: 0x3f7ff900..0x3f7ff903
  20: 0x3f7ff940..0x3f7ffa4b
  21: 0x3f7ffa80..0x3f7ffb8b
  22: 0x3f7ffbc0..0x3f7ffccb
  23: 0x3f7ffcf0..0x3f7ffd08
  24: 0x3f7ffd0c..0x3f7ffd24
  25: 0x3f7ffd28..0x3f7ffd72
  26: 0x3f7ffd74..0x3f7ffd8e
  27: 0x3f7ffd90..0x3f7ffdaa
  28: 0x3f7ffdac..0x3f7ffdc6
  29: 0x3f7ffdc8..0x3f7ffde2
  30: 0x3f7ffde4..0x3f7ffdfe
  31: 0x3f7ffe00..0x3f7ffedf
  32: 0x3f7ffee8..0x3f7fff9f
  33: 0x3f7fffb0..0x3fffffff
```

<!-- Source CN PDF p.9, unit 60 -->

### 2.3 ゾーン情報 {#23-zoneinfo}

<!-- Source CN PDF p.9, unit 61 -->

```text
cat /proc/zoneinfo
```

<!-- Source CN PDF p.9, unit 62 -->

```text
Node 0, zone DMA32
  per-node stats
      nr_inactive_anon 28250
      nr_active_anon 34245
      nr_inactive_file 29724
      nr_active_file 33943
      nr_unevictable 806
      nr_slab_reclaimable 10088
      nr_slab_unreclaimable 17495
      nr_isolated_anon 0
    nr_isolated_file 0
    workingset_refault 258089
    workingset_activate 54883
    workingset_restore 35120
    workingset_nodereclaim 4574
    nr_anon_pages 59384
    nr_mapped 65408
    nr_file_pages 70824
    nr_dirty 31
    nr_writeback 0
    nr_writeback_temp 0
    nr_shmem 1581
    nr_shmem_hugepages 0
    nr_shmem_pmdmapped 0
    nr_anon_transparent_hugepages 0
    nr_unstable 0
    nr_vmscan_write 148946
    nr_vmscan_immediate_reclaim 2540
    nr_dirtied 798484
    nr_written 938957
    nr_kernel_misc_reclaimable 0
    nr_unreclaimable_pages 0
    nr_ion_heap 0
    nr_ion_heap_pool 0
    nr_gpu_heap 0
pages free 133183
      min 1221
      low 6006
      high 6380
      spanned 523776
      present 523776
      managed 374424
      protection: (0, 0, 0)
    nr_free_pages 133183
    nr_zone_inactive_anon 28250
    nr_zone_active_anon 34245
    nr_zone_inactive_file 29724
    nr_zone_active_file 33943
    nr_zone_unevictable 806
    nr_zone_write_pending 31
    nr_mlock 806
    nr_page_table_pages 10425
    nr_kernel_stack 18256
    nr_bounce 0
    nr_zspages 26061
    nr_free_cma 0
pagesets
  cpu: 0
            count: 342
            high: 378
            batch: 63
vm stats threshold: 30
  cpu: 1
            count: 301
            high: 378
            batch: 63
  vm stats threshold: 30
    cpu: 2
              count: 32
              high: 378
              batch: 63
  vm stats threshold: 30
    cpu: 3
              count: 296
              high: 378
              batch: 63
  vm stats threshold: 30
  node_unreclaimable: 0
  start_pfn: 512
Node 0, zone Normal
  pages free 0
        min 0
        low 0
        high 0
        spanned 0
        present 0
        managed 0
        protection: (0, 0, 0)
Node 0, zone Movable
  pages free 0
        min 0
        low 0
        high 0
        spanned 0
        present 0
        managed 0
        protection: (0, 0, 0)
```

<!-- Source CN PDF p.11, unit 65 -->

## 3. . 無料のメモリ {#3-free-memory}

<!-- Source CN PDF p.11, unit 66 -->

### 3.1 無料 {#31-free}

<!-- Source CN PDF p.11, unit 67 -->

`total`: カーネルページ管理下の合計メモリ。

<!-- Source CN PDF p.11, unit 68 -->

`used`: 現在使用中のメモリ。

<!-- Source CN PDF p.11, unit 69 -->

`free`: 空きメモリ。

<!-- Source CN PDF p.11, unit 70 -->

`shared`: 共有メモリ。匿名ページを例としてソースで説明されています。

<!-- Source CN PDF p.11, unit 71 -->

`buffers`: バッファメモリ。

<!-- Source CN PDF p.11, unit 72 -->

`cached`: キャッシュメモリ。

<!-- Source CN PDF p.11, unit 73 -->

ソースではキャッシュとバッファを次のように区別します。キャッシュにより読み取りが高速化されます。以前に読み取られたデータはメモリ内に残るため、後の読み取りではディスクにアクセスする必要がありません。バッファにより書き込みが高速化されます。分散した書き込みは最初にメモリに収集され、次にバッチでディスクに書き込まれるため、ディスクの断片化と繰り返しのシークが軽減されます。これはソースの簡略化された説明であり、最新の Linux キャッシュの完全な説明ではありません。

<!-- Source CN PDF p.12, unit 74 -->

```text
free
```

<!-- Source CN PDF p.12, unit 75 -->

```text
                  total used free shared buffers
  Mem: 1533640704 1308901376 224739328 6422528 921600
-/+ buffers/cache: 1307979776 225660928
  Swap: 766816256 401342464 365473792
```

<!-- Source CN PDF p.12, unit 76 -->

```text
free -m
```

<!-- Source CN PDF p.12, unit 77 -->

```text
                  total used free shared buffers
  Mem: 1462 1249 213 6 0
-/+ buffers/cache: 1248 214
  Swap: 731 382 348
```

<!-- Source CN PDF p.12, unit 78 -->

```text
free -h
```

<!-- Source CN PDF p.12, unit 79 -->

```text
                total used free shared buffers
Mem: 1.4G 1.2G 212M 6.1M 900K
-/+ buffers/cache: 1.2G 213M
Swap: 731M 383M 349M
```

<!-- Source CN PDF p.12, unit 80 -->

## 4. . キャッシュのクリア {#4-clearing-caches}

<!-- Source CN PDF p.12, unit 81 -->

### 4.1 drop_caches {#41-drop_caches}

<!-- Source CN PDF p.12, unit 82 -->

```text
echo x > /proc/sys/vm/drop_caches
```

<!-- Source CN PDF p.12, unit 83 -->

ページキャッシュをクリアします:

<!-- Source CN PDF p.12, unit 84 -->

```text
echo 1 > /proc/sys/vm/drop_caches
```

<!-- Source CN PDF p.12, unit 85 -->

dentry と inode をクリアします。

<!-- Source CN PDF p.12, unit 86 -->

```text
echo 2 > /proc/sys/vm/drop_caches
```

<!-- Source CN PDF p.12, unit 87 -->

リストされているすべてのキャッシュ (ページキャッシュ、デントリ、および i ノード) をクリアします。

<!-- Source CN PDF p.12, unit 88 -->

```text
echo 3 > /proc/sys/vm/drop_caches
```

<!-- Source CN PDF p.13, unit 89 -->

## 5. .. 仮想メモリ使用量 {#5-virtual-memory-usage}

<!-- Source CN PDF p.13, unit 90 -->

### 5.1 vmallocinfo {#51-vmallocinfo}

<!-- Source CN PDF p.13, unit 91 -->

```text
cat /proc/vmallocinfo
```

<!-- Source CN PDF p.13, unit 92 -->

```text
0x0000000000000000-0x0000000000000000 8192 bpf_jit_binary_alloc+0x70/0x110
pages=1 vmalloc
...
0x0000000000000000-0x0000000000000000 20480 start_kernel+0x330/0x4f0
pages=4 vmalloc
0x0000000000000000-0x0000000000000000 8192 of_iomap+0x4c/0xb8
phys=0x00000000fdd00000 ioremap
0x0000000000000000-0x0000000000000000 20480 start_kernel+0x330/0x4f0
pages=4 vmalloc
0x0000000000000000-0x0000000000000000 8192 of_iomap+0x4c/0xb8
phys=0x00000000fdd20000 ioremap
0x0000000000000000-0x0000000000000000 20480 start_kernel+0x330/0x4f0
pages=4 vmalloc
```

<!-- Source CN PDF p.13, unit 93 -->

### 5.2 vmstat {#52-vmstat}

<!-- Source CN PDF p.13, unit 94 -->

```text
cat /proc/vmstat
```

<!-- Source CN PDF p.13, unit 95 -->

## 6. .. 記憶圧力 {#6-memory-pressure}

<!-- Source CN PDF p.13, unit 96 -->

### 6.1 圧力 {#61-pressure}

<!-- Source CN PDF p.13, unit 97 -->

```text
cat /proc/pressure/memory
```

<!-- Source CN PDF p.13, unit 98 -->

VSS — 仮想セット サイズ: 共有ライブラリを含む仮想メモリの使用量。

<!-- Source CN PDF p.13, unit 99 -->

RSS — 常駐セット サイズ: 共有ライブラリを含む実際の物理メモリ使用量。

<!-- Source CN PDF p.13, unit 100 -->

PSS — 比例セット サイズ: 比例的に割り当てられた共有ライブラリ メモリによる物理メモリの使用量。

<!-- Source CN PDF p.13, unit 101 -->

USS — 固有のセット サイズ: 共有ライブラリを除く、プロセスによって排他的に使用される物理メモリ。

<!-- Source CN PDF p.13, unit 102 -->

情報源によって与えられる通常の関係は `VSS >= RSS >= PSS >= USS` です。

{% endraw %}
