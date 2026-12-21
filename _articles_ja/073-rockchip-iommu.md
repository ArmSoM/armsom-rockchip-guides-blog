---
title: 'Rockchip Linux IOMMU V1/V2: ページ テーブル、DMA マッピング、およびトラブルシューティング'
description: V2ページテーブル、RK3588ダンプ、DMA/DRM/システムヒープと18のFAQセクションで完全な中国V1.2.0ベースライン。
translation_key: 073-rockchip-iommu
slug: 073-rockchip-iommu
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- IOMMU
keywords: ArmSoM Rockchip Rockchip イオム
excerpt: V2ページテーブル、RK3588ダンプ、DMA/DRM/システムヒープと18のFAQセクションで完全な中国V1.2.0ベースライン。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux IOMMU V1/V2: ページ テーブル、DMA マッピング、およびトラブルシューティング

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

CN V1.2.0 ベースラインに基づく、ArmSoM システムを適応させるためのプラットフォーム リファレンス。 JP V1.0.1の比較。ここでは、ボード、SDK/BSP、カーネル、または配線の組み合わせはハードウェア検証されていません。以下のソース範囲は、すべての ArmSoM ボードまたはカーネルがこれらの機能をサポートすると主張するものではありません。正確な SoC、ボード回路図、SDK/BSP、カーネル ドライバー、pinmux を確認してください。コマンド、パッチ、ログ、測定値はソース例であり、ArmSoM テスト結果ではありません。

ユーザの承認によって、すべての言語は、V2レイアウトを含む中国V1.2.0に従います、RK3588のページダンプ、システムヒープマッピングとFAQ 5.9–5.18 EN V1.0.1から欠落しています。 加算は中国のソースページコメントを保持します。 英語/ロシア語は、4つの一般的な数字のための英語のオリジナルをマッチングします。 2つのV2図は、英語の同等が供給されていないため、中国語オリジナルを使用しています。 古い英語の式は、中国語の使用&使用場所と中国語のベースを使用しており、両方のバリエーションで使用されている。

| ソースSoC | ソースカーネルスコープ |
| --- | --- |
| ROCKCHIP | 4.4/4.19/5.10/6.1 |

IOMMU は 32 ビット仮想アドレスを物理アドレスに変換し、読み取り/書き込み許可ビットを提供し、ページ フォールトおよびバス例外割り込みを発生させることができます。

[編集メモ](/docs/rockchip-iommu/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, unit 0 -->

## 1. . IOMMU構造 {#1-iommu-structure}

<!-- Source CN PDF p.4, unit 1 -->

2 レベルのページテーブル構造が使用されます。

<!-- Source CN PDF p.4, unit 2 -->

![IOMMU 2 レベルページテーブル構造 — ソース EN PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure1.webp)

*IOMMU の 2 レベルのページテーブル構造 — 出典 EN PDF p.6.*

<!-- Source CN PDF p.4, unit 3 -->

![32ビット IOMMU 仮想アドレスフィールド — ソース EN PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure2.webp)

*32 ビット IOMMU 仮想アドレス フィールド — ソース EN PDF p.6.*

<!-- Source CN PDF p.4, unit 4 -->

32 ビット アドレスには、ページ内の 10 ビットの第 1 レベル テーブル オフセット、10 ビットの第 2 レベル テーブル オフセット、および 12 ビット オフセットが含まれます。

<!-- Source CN PDF p.4, unit 5 -->

DTE 構造:

<!-- Source CN PDF p.4, unit 6 -->

![IOMMU V1 DTE レイアウト — ソース EN PDF p.6](/docs/rockchip-iommu/assets/en-p06-figure3.webp)

*IOMMU V1 DTE レイアウト — ソース EN PDF p.6.*

<!-- Source CN PDF p.4, unit 7 -->

V2 DTE 構造 (中国語 V1.2.0 ソース):

<!-- Source CN PDF p.4, unit 8 -->

![IOMMU V2 DTE レイアウト — CN PDF p.4 をソース](/docs/rockchip-iommu/assets/cn-p04-figure4.webp)

*IOMMU V2 DTE レイアウト — ソース CN PDF p.4.*

<!-- Source CN PDF p.4, unit 9 -->

bit0: 次のレベルのページテーブルが存在するかどうか。

<!-- Source CN PDF p.4, unit 10 -->

PTE 構造:

<!-- Source CN PDF p.5, unit 11 -->

![IOMMU V1 PTE レイアウトと権限 — ソース EN PDF p.7](/docs/rockchip-iommu/assets/en-p07-figure1.webp)

*IOMMU V1 PTE のレイアウトと権限 — 出典 EN PDF p.7.*

<!-- Source CN PDF p.5, unit 12 -->

bit0: 物理ページが存在するかどうか。

<!-- Source CN PDF p.5, unit 13 -->

bit1: 読み取り許可。

<!-- Source CN PDF p.5, unit 14 -->

bit2：書き込み許可。

<!-- Source CN PDF p.5, unit 15 -->

V2 PTE 構造 (中国語 V1.2.0 ソース):

<!-- Source CN PDF p.5, unit 16 -->

![IOMMU V2 PTE レイアウト — CN PDF のソース](/docs/rockchip-iommu/assets/cn-p05-figure2.webp)

*IOMMU V2 PTE レイアウト — 出典 CN PDF p.5.*

前述の V1 のテキストでは bit1=読み取り、bit2=書き込みとなっていますが、V2 の図では bit2=読み取り許可、bit1=書き込み許可 (bit0=ページ存在) とラベル付けされています。このバージョン固有の不一致は、示されているとおりに正確に保持されます。一致するドライバー/TRM を確認せずに、V1 権限を V2 に適用しないでください。ハードウェア検証は実行されませんでした。

<!-- Source CN PDF p.5, unit 17 -->

## 2. . IOMMUドライバー {#2-iommu-driver}

<!-- Source CN PDF p.5, unit 18 -->

### 2.1 ドライバーファイル {#21-driver-file}

<!-- Source CN PDF p.5, unit 19 -->

ドライバー ファイルの場所:

<!-- Source CN PDF p.5, unit 20 -->

```text
drivers/iommu/rockchip-iommu.c
```

<!-- Source CN PDF p.5, unit 21 -->

### 2.2 DTS ノードの構成 {#22-dts-node-configuration}

<!-- Source CN PDF p.5, unit 22 -->

DTS の設定については、`Documentation/devicetree/bindings/iommu/rockchip,iommu.txt` を参照してください。主なパラメータを以下に説明します。

<!-- Source CN PDF p.5, unit 23 -->

`compatible = "rockchip,iommu";`

<!-- Source CN PDF p.5, unit 24 -->

`compatible = "rockchip,iommu-v2";` — V2、中国の V1.2.0 ソースから。

<!-- Source CN PDF p.6, unit 25 -->

ソースは、互換性のある値がデバイスの IOMMUs によって共有されていることを示します。 これは、ページ障害などの例外割込みのために `interrupts = <GIC_SPI 119 IRQ_TYPE_LEVEL_HIGH 0>;` をリストします。 この例を保存し、実際の DTS 結合に対してそれを検証します。 ソースには、上記の V1 と V2 互換の文字列の両方があります。

<!-- Source CN PDF p.6, unit 26 -->

`clocks = <&cru ACLK_VOP1>, <&cru HCLK_VOP1>;`

<!-- Source CN PDF p.6, unit 27 -->

`clock-names = "aclk", "hclk";` — IOMMU とマスターがクロックを共有します。これらのエントリにより、IOMMU ドライバーがクロックを独立して制御できるようになります。

<!-- Source CN PDF p.6, unit 28 -->

`power-domains = <&power RK3399_PD_VOPL>;` — IOMMU ドライバーでのパワードメイン操作を有効にします。

<!-- Source CN PDF p.6, unit 29 -->

`iommu-cells = <0>;` — ソースは 0 が必要です。 iommu.txt を参照してください。 このソースのスペルで欠落している `#` は、エディタのノートに保持され、フラグが付けられます。

<!-- Source CN PDF p.6, unit 30 -->

## 3. . IOMMUの使用 {#3-using-iommu}

<!-- Source CN PDF p.6, unit 31 -->

Rockchip IOMMU ドライバーは、IOMMU フレームワークに依存します。

<!-- Source CN PDF p.6, unit 32 -->

```text
drivers/iommu/iommu.c
```

<!-- Source CN PDF p.6, unit 33 -->

主に以下のコールバックを実装します。

<!-- Source CN PDF p.6, unit 34 -->

```text
struct iommu_ops rk_iommu_ops
```

<!-- Source CN PDF p.6, unit 35 -->

マスターは、次のようにフレームワーク API を呼び出して IOMMU を操作します。

<!-- Source CN PDF p.6, unit 36 -->

**1.イオムアタッチ**

<!-- Source CN PDF p.6, unit 37 -->

```text
iommu_attach_device -> rk_iommu_attach_device /* enable iommu */
```

<!-- Source CN PDF p.6, unit 38 -->

**2.イオム デタッチ**

<!-- Source CN PDF p.6, unit 39 -->

```text
iommu_detach_device -> rk_iommu_detach_device /* disable iommu */
```

<!-- Source CN PDF p.6, unit 40 -->

**3.イオムマップ**

<!-- Source CN PDF p.6, unit 41 -->

```text
iommu_map -> rk_iommu_map
```

<!-- Source CN PDF p.6, unit 42 -->

仮想アドレスと物理的なアドレス間でページテーブルを作成し、マッピングを行います。 デバッグ中に iommu_map 内の dbg 出力を有効にしてマッピングを観察します。

<!-- Source CN PDF p.6, unit 43 -->

**4. iommu unmap**

<!-- Source CN PDF p.6, unit 44 -->

```text
iommu_unmap -> rk_iommu_unmap
```

<!-- Source CN PDF p.7, unit 45 -->

仮想構造マッピングと無料の仮想アドレス空間を削除します。iommu_unmap内のdbg出力を有効にして、マッピングを解除します。

<!-- Source CN PDF p.7, unit 46 -->

**5.ドメイン割り当て**

<!-- Source CN PDF p.7, unit 47 -->

```text
iommu_domain_alloc -> rk_iommu_domain_alloc
```

<!-- Source CN PDF p.7, unit 48 -->

アタッチ/デタッチで使用するページテーブルのベースアドレスを割り当てます。

<!-- Source CN PDF p.7, unit 49 -->

**6.ドメイン無料**

<!-- Source CN PDF p.7, unit 50 -->

```text
iommu_domain_free -> rk_iommu_domain_free
```

<!-- Source CN PDF p.7, unit 51 -->

ページテーブルの空きスペース。

<!-- Source CN PDF p.7, unit 52 -->

**7. ダンプ IOMMU ページ表。 RK3399 vopl_iommu およびバーチャル アドレス VA=0x00001000 のために、この順序を使用して下さい。 a. 第一レベル テーブルの基盤 DT を得て下さい:**

<!-- Source CN PDF p.7, unit 53 -->

```text
io -4 0xff8f3f00
```

<!-- Source CN PDF p.7, unit 54 -->

. . 第一レベルのテーブルオフセットを計算します。

<!-- Source CN PDF p.7, unit 55 -->

```text
index1 = VA >> 22
```

<!-- Source CN PDF p.7, unit 56 -->

. . 第一レベルのエントリの物理的なアドレスを計算します。 DTE:

<!-- Source CN PDF p.7, unit 57 -->

```text
DTE = index1 * 4 + DT
```

<!-- Source CN PDF p.7, unit 58 -->

d. . 第二レベルのテーブルベースPTを入手:

<!-- Source CN PDF p.7, unit 59 -->

```text
PT = io -4 DTE
```

<!-- Source CN PDF p.7, unit 60 -->

. . 第二レベルのテーブルオフセットを計算します。

<!-- Source CN PDF p.7, unit 61 -->

```text
index2 = VA & 0x3ff000
```

<!-- Source CN PDF p.7, unit 62 -->

. . 第二レベルのエントリの物理アドレスを計算します。 PTE:

<!-- Source CN PDF p.7, unit 63 -->

```text
PTE = index2 * 4 + PT
```

<!-- Source CN PDF p.7, unit 64 -->

. . 物理ページアドレス、ページを取得する:

<!-- Source CN PDF p.7, unit 65 -->

```text
page = io -4 PTE
```

<!-- Source CN PDF p.7, unit 66 -->

. . オフセット、オフセットを計算します。

<!-- Source CN PDF p.7, unit 67 -->

```text
offset = page + (VA & 0xfff)
```

<!-- Source CN PDF p.8, unit 68 -->

ソースは、仮想アドレス 0x00001000 に対応する物理的なアドレスをオフセットします。マスターはそこにデータを検査することができます。 RK3588 vop_mmu の V=0x00001000 では、中国 V1.2.0 ソースは、次のシーケンスを追加します。 a. 第一レベルのテーブルベース DT を入手してください:

<!-- Source CN PDF p.8, unit 69 -->

```text
DT = io -4 0xfdd97e00
DT = ((DT & 0xf0) << 32) | ((DT & 0xf00) << 24) | (DT & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 71 -->

. . 第一レベルのテーブルオフセットを計算します。

<!-- Source CN PDF p.8, unit 72 -->

```text
index1 = VA >> 22
```

<!-- Source CN PDF p.8, unit 73 -->

. . 物理的なアドレスを計算 DTE:

<!-- Source CN PDF p.8, unit 74 -->

```text
DTE = index1 * 4 + DT
```

<!-- Source CN PDF p.8, unit 75 -->

d. . 第二レベルのテーブルベースPTを入手:

<!-- Source CN PDF p.8, unit 76 -->

```text
PT = io -4 DTE
PT = ((PT & 0xf0) << 32) | ((PT & 0xf00) << 24) | (PT & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 78 -->

. . 第二レベルのテーブルオフセットを計算します。

<!-- Source CN PDF p.8, unit 79 -->

```text
index2 = VA & 0x3ff000
```

<!-- Source CN PDF p.8, unit 80 -->

. . 物理的なアドレスを計算 PTE:

<!-- Source CN PDF p.8, unit 81 -->

```text
PTE = index2 * 4 + PT
```

<!-- Source CN PDF p.8, unit 82 -->

. . 物理ページアドレスページを取得する:

<!-- Source CN PDF p.8, unit 83 -->

```text
page = io -4 PTE
page = ((page & 0xf0) << 32) | ((page & 0xf00) << 24) | (page & 0xfffff000)
```

<!-- Source CN PDF p.8, unit 85 -->

. . オフセットを計算して下さい:

<!-- Source CN PDF p.8, unit 86 -->

```text
offset = page + (VA & 0xfff)
```

<!-- Source CN PDF p.8, unit 87 -->

ソース呼び出しは、VA=0x00001000 に対応する物理アドレスをオフセットします。マスターはそれを使用してデータを検査できます。式は文字通り再現されており、ハードウェア上では検証されていません。

<!-- Source CN PDF p.8, unit 88 -->

**8. dma マッピング。 ａ． IOMMU のないデバイスの場合:**

<!-- Source CN PDF p.9, unit 89 -->

```text
ARM32: dev->dma_ops = arm_dma_ops;
ARM64: dev->dma_ops = arm64_swiotlb_dma_ops;
```

<!-- Source CN PDF p.9, unit 90 -->

. . IOMMU装置のため:

<!-- Source CN PDF p.9, unit 91 -->

```text
ARM32: dev->dma_ops = iommu_ops;
ARM64: dev->dma_ops = iommu_dma_ops;
```

<!-- Source CN PDF p.9, unit 92 -->

dma_alloc_attrsを例に挙げる:

<!-- Source CN PDF p.9, unit 93 -->

**1. 非IOMMUデバイスの場合、dma_opsのアソックコールバック(a)は、連続した物理メモリとカーネルの仮想アドレスを割り当てます。**

<!-- Source CN PDF p.9, unit 94 -->

**2. IOMMUデバイスの場合、dma_ops(b)から割り当てられた割り当ては、物理メモリを割り当て、フレームワークを通してiommu_mapを呼び出して、ページテーブルと仮想対物マッピングを作成します。 初期のIOMMU仮想アドレスとカーネルの仮想アドレスを返します。**

<!-- Source CN PDF p.9, unit 95 -->

最小限の IOMMU 使用シーケンスは次のとおりです。

<!-- Source CN PDF p.9, unit 96 -->

```text
1. domain = iommu_domain_alloc(&platform_bus_type);
2. iommu_map(domain, iova, paddr, size, prot)；
3. iommu_attach_device(domain, dev)；
4. master启动访问iommu
```

<!-- Source CN PDF p.9, unit 97 -->

IOMMUは、ion/drmなどのアロケータに埋め込むことができる基本コンポーネントです。 ARM64 DRMでは、完全なIOMMUバッファの割り当てとマッピングシーケンスが以下のものになります。

<!-- Source CN PDF p.9, unit 98 -->

```text
rockchip_gem_alloc_buf ->
rockchip_gem_get_pages ->
rockchip_gem_iommu_map ->
iommu_map_sg ->
iommu_map
```

<!-- Source CN PDF p.9, unit 99 -->

fd を渡すときの IOMMU マッピング:

<!-- Source CN PDF p.9, unit 100 -->

DRM パス:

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

システム ヒープ パス:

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

## 4. . カーネルの設定 {#4-kernel-configuration}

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

## 5. .. よくある質問 {#5-iommu-frequently-asked-questions}

<!-- Source CN PDF p.10, unit 107 -->

### 5.1 ページフォルト割り込み {#51-page-fault-interrupt}

<!-- Source CN PDF p.10, unit 108 -->

ページフォールト割り込みは、現在アクセスされている仮想アドレスに対応するマッピングがないことを意味します。マスターでは、マッピングされていないアドレスへのアクセス、範囲外へのアクセス、またはマッピング前にアクセスを開始するという 3 つのケースが発生しました。

<!-- Source CN PDF p.10, unit 109 -->

### 5.2 IOMMU の有効化/停止の失敗 {#52-iommu-enable-stall-failure}

<!-- Source CN PDF p.10, unit 110 -->

IOMMU ページフォールトがすでに発生している可能性があり、マスターはそれを処理せずにアクセスを継続します。ログを検査します。

<!-- Source CN PDF p.10, unit 111 -->

クロックの処理が正しくないことも考えられます。これらの原因を排除するために、PD と CLK を一時的に有効にしておきます。

<!-- Source CN PDF p.11, unit 112 -->

### 5.3 アクセスできない IOMMU レジスタ {#53-inaccessible-iommu-registers}

<!-- Source CN PDF p.11, unit 113 -->

マスターのパワードメイン処理は、IOMMUのパワードメインを有効にする前に、pm_runtime_get_sync/pm_runtime_put_syncを誤って使用することがあります。

<!-- Source CN PDF p.11, unit 114 -->

### 5.4 継続的な IOMMU 割り込み {#54-continuous-iommu-interrupts}

<!-- Source CN PDF p.11, unit 115 -->

DTSの割り込み番号が間違っている可能性があります。

<!-- Source CN PDF p.11, unit 116 -->

マスターはマップされていない IOVA に継続的にアクセスできます。これには、多くの場合、ディスプレイの障害が伴います。

<!-- Source CN PDF p.11, unit 117 -->

### 5.5 起動時の表示のちらつき {#55-boot-time-display-flicker}

<!-- Source CN PDF p.11, unit 118 -->

VOP の表示中に IOMMU を有効にすると、データのフェッチが中断される可能性があります。フレーム有効スイッチングのないチップでは、VOP がフェッチされなくなるまで待ってから IOMMU を有効にしてください。

<!-- Source CN PDF p.11, unit 119 -->

### 5.6 異常な IOMMU レジスタ {#56-abnormal-iommu-registers}

<!-- Source CN PDF p.11, unit 120 -->

IOMMU レジスタへの境界外のマスター アクセスがこの問題を引き起こす可能性があります。

<!-- Source CN PDF p.11, unit 121 -->

IOMMU はその IP 内に統合されているため、マスター IP 全体をリセットすると IOMMU もリセットされます。

<!-- Source CN PDF p.11, unit 122 -->

マスター リセット後、IOMMU レジスタ構成を復元します。

<!-- Source CN PDF p.11, unit 123 -->

### 5.7 IOMMU デバイスリンク統合 {#57-iommu-device-link-integration}

<!-- Source CN PDF p.11, unit 124 -->

パワードメイン制御はマスターに渡されます。 pm_runtime_get/pm_runtime_putの正しい使用を保障して下さい。

<!-- Source CN PDF p.11, unit 125 -->

マスターのpm_runtime_getを呼び出すと、IOMMUが有効になります。

<!-- Source CN PDF p.11, unit 126 -->

マスターでpm_runtime_putを呼び出すと、IOMMUが無効になります。

<!-- Source CN PDF p.11, unit 127 -->

### 5.8 ページテーブルのメンテナンス {#58-page-table-maintenance}

<!-- Source CN PDF p.11, unit 128 -->

ARM32では、vepuやvdpuなどのIMMUをシェアするマスターは、ページテーブルを別々に必要とし、アクセス前に適切なテーブルを取り付けなければなりません。 ARM64はページテーブルを共有しているため、繰り返し添付は不要です。

<!-- Source CN PDF p.11, unit 129 -->

### 5.9 高クロック周波数でのリセット障害 {#59-reset-failure-at-high-clock-frequency}

<!-- Source CN PDF p.11, unit 130 -->

RK3288 は、VOP ページ障害をトリガーすることができます。VOP がオーバークロックされている場合、VOP IOMMU の強制リセットが失敗する可能性があります。VOP IOMMU を添付するときに、ソース回避策は、強制リセットをスキップすることです。

<!-- Source CN PDF p.12, unit 131 -->

### 5.10 RK3128/RK3126 の読み不可な VOP IOMMU {#510-unreadable-vop-iommu-on-rk3128rk3126}

<!-- Source CN PDF p.12, unit 132 -->

これらのチップの VOP IOMMU レジスタは読み取ることができません。この回避策を VOP IOMMU DTS 構成に追加します。

<!-- Source CN PDF p.12, unit 133 -->

```text
rockchip,skip-mmu-read
```

<!-- Source CN PDF p.12, unit 134 -->

ドライバーは関連する読み取り値をスキップします。そのフラグは iommu->skip_read です。

<!-- Source CN PDF p.12, unit 135 -->

### 5.11 リセット動作 {#511-reset-operation}

<!-- Source CN PDF p.12, unit 136 -->

ISP IOMMU をリセットした後、リセットが成功したとしてもステータス レジスタが完了を確認しないことがあります。この回避策を ISP IOMMU DTS ノードに追加します。

<!-- Source CN PDF p.12, unit 137 -->

```text
rockchip,disable-mmu-reset
```

<!-- Source CN PDF p.12, unit 138 -->

これにより、ISP IOMMUのリセットがスキップされます。ドライバフラグはiommu->reset_disabledです。

<!-- Source CN PDF p.12, unit 139 -->

### 5.12 書き込みコマンドが確実に有効になるようにする {#512-ensuring-write-commands-take-effect}

<!-- Source CN PDF p.12, unit 140 -->

ソース名 RK1126 と RV1109 rkvenc IOMMU おそらく書き込みコマンドを失う; 繰り返しは、これを避けるために数回書いています。 RK1126 は、書面で保存され、検証が必要です。

<!-- Source CN PDF p.12, unit 141 -->

### 5.13 VOP IOMMU の自動接続を無効にする {#513-disable-automatic-vop-iommu-attach}

<!-- Source CN PDF p.12, unit 142 -->

4.19 カーネル以降、VOP はデバイス ノードの登録時に自動的に接続されるのではなく、明示的に IOMMU を接続するため、U-Boot からカーネルへのハンドオーバー時の表示の問題が防止されます。

<!-- Source CN PDF p.12, unit 143 -->

### 5.14 IOMMU TLB フラッシュによるパフォーマンスの損失 {#514-performance-loss-from-iommu-tlb-flushing}

<!-- Source CN PDF p.12, unit 144 -->

マッピングには TLB フラッシュが必要です。バッファが断片化すると、多数のフラッシュが発生し、パフォーマンスが低下する可能性があります。 TLB が 1 回だけフラッシュされるようにフラグを追加します。

<!-- Source CN PDF p.12, unit 145 -->

### 5.15 VOP IOMMU の 1 対 1 マッピング {#515-one-to-one-mapping-for-vop-iommu}

<!-- Source CN PDF p.12, unit 146 -->

ワンツーワンマッピングでは、U-Boot/kernelの移行時にフレーム効果の高いアップデートを待ち受けるような、ディスプレイの不具合を回避します。例えば、RK356XはIOMMUよりも多くのマスターを持っていますので、フレーム効果の高い更新を待っています。アイデンティティマッピングは、その問題を回避します。

<!-- Source CN PDF p.13, unit 147 -->

### 5.16 2 つの IOMMU を備えた 1 つのマスター {#516-one-master-with-two-iommus}

<!-- Source CN PDF p.13, unit 148 -->

特別な要件が適用されない限り、両方の IOMMU が同じページ テーブルを使用するようにマスター ドライバーを最適化します。

<!-- Source CN PDF p.13, unit 149 -->

ソースの新しい IOMMU ドライバーは、1 つのマスターの複数の IOMMU 間で同じページ テーブルを自動的に共有します。マスタードライバーの介入は必要ありません。

<!-- Source CN PDF p.13, unit 150 -->

### 5.17 PX30 H.264/H.265の切換え {#517-px30-h264h265-switching}

<!-- Source CN PDF p.13, unit 151 -->

次の切り替え順序を使用します。

<!-- Source CN PDF p.13, unit 152 -->

1. すべてのクロックが有効になっていることを確認します。
2. すべての電源ドメインが有効になっていることを確認します。
3. すべての IOMMU を無効にします。
4. GRFを切り替えます。
5. 現在の IOMMU を有効にします。

<!-- Source CN PDF p.13, unit 157 -->

### 5.18 RK3368 VPUおよびHEVC同時操作の失敗 {#518-rk3368-vpu-and-hevc-simultaneous-operation-failures}

<!-- Source CN PDF p.13, unit 158 -->

RK3368 VPUとHEVCは、IOMMU TLBを共有しています。 TLBの操作をシリアライズし、そこでマッピング操作を行い、故障を防ぎます。

{% endraw %}
