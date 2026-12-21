---
title: 'Rockchip SLAVE DSMC ガイド: ローカル バス、予約済みメモリ、および割り込み'
description: 'Rockchip SLAVE DSMC ガイド: ローカル バス、予約メモリ、および割り込みに関する完全な技術セクション、コード、パラメータ、およびソースの注意事項。'
translation_key: 056-rockchip-slave-dsmc
slug: 056-rockchip-slave-dsmc
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- DSMC
keywords: ArmSoM Rockchip Rockchipスレーブ-dsmc
excerpt: 'Rockchip SLAVE DSMC ガイド: ローカル バス、予約メモリ、および割り込みに関する完全な技術セクション、コード、パラメータ、およびソースの注意事項。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip SLAVE DSMC ガイド: ローカル バス、予約済みメモリ、および割り込み

この完全なソースベースの技術の記事はArmSoMプラットフォームリファレンスです。 ソーススコープ:RK3506、Linuxカーネル6.1。 実際のボード、SoC、SDK/BSPブランチ、ピン、周辺機器を検証して使用する前に確認します。 ボードレベルのハードウェア検証が行われず、すべてのArmSoMボードのサポートは黙っていません。 出力と測定は、ArmSoMテスト結果ではなく、ソース例です。

中国語は中国の情報源に従います。英語は英語のソースに従います。英語の技術本体をロシア語に完全に翻訳します。コード、コメント、コマンド出力はソース言語を保持します。中国語では中国語の PDF の図を使用します。英語とロシア語では、英語の PDF の図を使用します。

バージョン: 中国語 V1.0.0 および英語 V1.0.1。英語版には漢字の修正が記録されています。技術的な内容が対応しています。割り込みセクションは中国語で 2.4、英語/ロシア語で 3 です。元の番号付けとコード識別子は保持されます。

**操作上の注意:** 予約メモリ、DMA、ピンの多重化、およびデバイスの書き込みはハードウェアに影響を与えます。読み取り用のコマンドが用意されています。ハードウェア操作は実行されませんでした。回路図、電源、タイミング、実際のデバイスを検証します。 DTS 内の xxx または省略記号はソース プレースホルダーであり、完全に使用可能な構成ではありません。

ソースと修復: [編集メモ](/docs/rockchip-slave-dsmc/EDITORIAL-NOTES.md)。公式参照: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

ソース製品バージョン表 (PDF p.2; ソース範囲、ボードレベルの検証ではありません):

| チップセット | カーネルのバージョン |
| --- | --- |
| RK3506 | カーネル6.1 |

<!-- Source EN PDF p.4, block 0 -->

## 1. . プロフィール {#1-overview}

<!-- Source EN PDF p.4, block 1 -->

スレーブダブルデータレートシリアルメモリコントローラー(SLAVE DSMC)は、ローカルバスプロトコルをサポートし、RK-開発DSMCホストコントローラと同一の伝送プロトコルを備えたコントローラと組み合わせて使用する必要があります。 例えば、DSMCホストとDSMCローカルバススレーブとして動作する他のEVBが1つのEVBと接続できる2つのRK3506 EVBを接続することができます。 接続方法は、次の図に示します。

<!-- Source EN PDF p.4, block 2 -->

![2つのRK3506 EVBのソース接続例](/docs/rockchip-slave-dsmc/assets/en-p04-figure1.webp)

<!-- Source EN PDF p.4, block 3 -->

## 2. . SLAVE DSMCドライバー {#2-slave-dsmc-driver}

<!-- Source EN PDF p.4, block 4 -->

### 2.1 ドライバーファイル {#21-driver-files}

<!-- Source EN PDF p.4, block 5 -->

SLAVE DSMC のドライバー ファイルは次の場所にあります。

<!-- Source EN PDF p.4, block 6 -->

```text
drivers/memory/rockchip/dsmc-lb-slave.c /* DSMC local bus slave driver */
```

<!-- Source EN PDF p.4, block 7 -->

### 2.2 DTS の構成 {#22-dts-configuration}

<!-- Source EN PDF p.4, block 8 -->

```text
&dsmc_lb_slave {
    memory-region = <&dsmc_lb_slave_mem>; /* Memory region for dsmc local bus
slave */
    status = "okay"; /* Enable dsmc local bus slave */
};
&reserved_memory {
    /*
     * Memory region for dsmc local bus slave, generally occupying a continuous
space in DDR
     */
    dsmc_lb_slave_mem: dsmc-lb-slave-mem@6000000 {
        compatible = "rockchip,dsmc-lb-slave-mem";
        /* Define the start address and size of the memory space for dsmc local
bus slave */
        reg = <0x6000000 0x2000000>;
    };
};
```

<!-- Source EN PDF p.5, block 10 -->

デフォルトでは、DSMC ローカル バス スレーブに割り当てられたメモリ スペースは、DSMC ホストのマージされた FIFO スペースとして機能します。したがって、DSMC ローカル バス スレーブのメモリ空間範囲は、DSMC ホスト側の Rockchip,ranges プロパティ構成と一致している必要があります。

<!-- Source EN PDF p.5, block 11 -->

### 2.3 カーネル構成 {#23-kernel-configuration}

<!-- Source EN PDF p.5, block 12 -->

```text
Symbol: ROCKCHIP_DSMC_SLAVE [=y]
                             │
  │ Type : tristate
                             │
  │ Prompt: Rockchip Double Data Rate Serial Memory Controller(DSMC) slave
driver
                                 │
  │ Depends on: MEMORY [=y] && ARCH_ROCKCHIP
                             │
  │ Location:
                           │
  │ -> Device Drivers
                           │
  │ -> Memory Controller drivers (MEMORY [=y])
                             │
  │ -> Rockchip Double Data Rate Serial Memory Controller(DSMC) slave
driver (ROCKCHIP_DSMC_SLAVE [=y])
                    │
```

<!-- Source EN PDF p.6, block 13 -->

## 3. . インタールプト {#3-interrupts}

<!-- Source EN PDF p.6, block 14 -->

DSMCスレーブドライバは、割込みサービスのルーチンを登録します。DSMCホストがDSMCスレーブのLBC_CONxレジスタに書き込みすると、SLAVE_DSMC割(host2slave割込み)がトリガーされます。DSMCスレーブCPUが割込みを受けた後、それはrockchip_dsmc_lb_slave_irq割のサービスルーチンを実行します。非ゼロ値がLBC_CON15に書かれている場合、APP_CON15に書き込みによってスレーブ2ホスト割がトリガーされます。DSMCホストが自動的に中断した後、DMAが特定のハードウェア番号を転送します。

{% endraw %}
