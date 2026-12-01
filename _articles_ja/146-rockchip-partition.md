---
title: Rockchipの仕切り:完全な変数、GPT、CMDLINEおよびフラッシュ アドレス ガイド
description: Rockchipの仕切り:完全な変数、GPT、CMDLINEおよびフラッシュ アドレス ガイド — V1.5.1
excerpt: Rockchipの仕切り:完全な変数、GPT、CMDLINEおよびフラッシュ アドレス ガイド
translation_key: 146-rockchip-partition
slug: 146-rockchip-partition
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- GPT
- CMDLINE
- パラメータ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipの仕切り:完全な変数、GPT、CMDLINEおよびフラッシュ アドレス ガイド

中国語と英語のソースはV1.5.1です。 技術的な問題やテーブルは、すべて保持されます。 ArmSoMプラットフォーム参照:SoC、SDK/BSP、U-Boot、カーネル、ストレージ、既存のパーティションテーブルを正確に確認します。これは、すべてのボードに完全に適用されません。 RK3326はソース例です。 フラッシュ/パーティションコマンドやハードウェアテストは行いません。 負のソースにはスタンドアローンの技術的な数字が含まれています。

> ソースの矛盾を保持:プレビューATAGは0x00200800ですが、セクション2.6は0x60000800を言います。セクション2.7は、プレビュー/プラットフォームテーブルが3326と言う間、マシン:3226を言います。 updata.img のソースは、update.img にサイレント変更されるのではなく、保持されます。 フラッシュや再発はデータを消去することができます。 最初に確認してバックアップします。

技術的なpreface: Rockchipのアンドロイドはファームウェア版、貯蔵の仕切りおよび他のシステム設定を構成するために変数を使用します。 この重要なファイルは、各設定の理解とのみ変更されなければなりません。無効な構成は、正しい操作を防ぐことができます。 ファイルは 64KB を超過してはならない。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipツール](https://github.com/rockchip-linux/rkdeveloptool)

## 1. . パラメータファイルプレビュー {#1-parameter-file-preview}

パラメータファイルは主にパーティションテーブルを定義します。 GPT と従来の CMDLINE のパーティションをサポートしています。 コンテンツはプロジェクトやプラットフォームによって異なります。 ガイドでは、RK3326の例を使用します。 RK3326 GPTの変数定義:

```text
FIRMWARE_VER:9.0
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00002000@0x0000a000(dtb),0x00002000@0x0000c000(dtbo),0x00000800@0x0000e000(vbmeta),0x00010000@0x0000e800(boot),0x00030000@0x0001e800(recovery),0x00028000@0x0004e800(backup),0x00002000@0x00076800(security),0x00070000@0x00078800(cache),0x002d0000@0x000e8800(system),0x00008000@0x003b8800(metadata),0x00070000@0x003c0800(vendor),0x00020000@0x00430800(oem),0x00000400@0x00450800(frp),-@0x00450c00(userdata:grow)
uuid:system=af01642c-9b84-11e8-9b2a-234eb5e198a0
```

RK3326の遺産CMDLINE変数定義:

```text
FIRMWARE_VER:9.0
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
CMDLINE:console=ttyFIQ0 androidboot.console=ttyFIQ0 initrd=0x62000000,0x00800000 mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00002000@0x0000a000(dtb),0x00002000@0x0000c000(dtbo),0x00000800@0x0000e000(vbmeta),0x00010000@0x0000e800(boot),0x00030000@0x0001e800(recovery),0x00028000@0x0004e800(backup),0x00002000@0x00076800(security),0x00070000@0x00078800(cache),0x002d0000@0x000e8800(system),0x00008000@0x003b8800(metadata),0x00070000@0x003c0800(vendor),0x00020000@0x00430800(oem),0x00000400@0x00450800(frp),-@0x00450c00(userdata)
```

GPT の versus の 従来のパーティションの主なパラメータファイルの違い: タイプを定義します。 GPT.

たとえば userdata:grow の最後のパーティションに増やします。 uuid:system=af01642c-9b84-11e8-9b2a-234eb5e198a0 など、システムまたはrootfs UUIDを指定します。 パラメータファイル自体はNVM(EMMC、NANDなど)に書かれていません。そのmtdpartsパーティション定義とUUIDのみが使用されます。 アップグレードツールの互換性のために他の情報が存在します。

## 2. . ファイルの内容 {#2-file-contents}

### 2.1 FIRMWARE_VER:9.0 {#21-firmware_ver90}

| アイテム | FIRMWARE_VER |
| --- | --- |
| タイプ | 決定、X.Xのフォーマット |
| 値 | 0 - 255 |
| 説明 | updata.img をパッケージするときに使用される; アップグレードツールはこの値からファームウェアバージョンを識別します。 |

### 2.2 MACHINE_MODEL:RK3326 {#22-machine_modelrk3326}

| アイテム | MACHINE_MODEL |
| --- | --- |
| タイプ | ストリング |
| タイトル | 255 (最高) |
| 説明 | updata.imgをパッケージするのに使用される機械モデル。 アップグレードツールでプロジェクトが異なる5月と表示します。 回復更新の間に、ファームウェアがマシンにマッチするかどうかを確認することができます。 |

### 2.3 MACHINE_ID:007 {#23-machine_id007}

| アイテム | MACHINE_ID |
| --- | --- |
| タイプ | ストリング |
| タイトル | 255 (最高) |
| 説明 | updata.img 包装で使用される文字と数字の組み合わせ、製品開発 ID。 異なるプロジェクトでは、モデルを識別するために異なるIDを使用します。 回復アップデートはファームウェアの互換性をチェックするために使用できます。 |

### 2.4 製造人: rk3326 {#24-manufacturerrk3326}

| アイテム | MANUFACTURER |
| --- | --- |
| タイプ | ストリング |
| タイトル | 255 (最高) |
| 説明 | updata.img 包装用メーカー情報、アップグレードツールで編集可能で表示。 |

### 寸法: Ø の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm {#25-magic0x5041524b}

| アイテム | MAGIC |
| --- | --- |
| タイプ | 六角形 |
| 値 | 0x5041524B (固定される) |
| 説明 | MAGIC 署名; 変更しないでください。 一部のAPはDTSを使用し、このフィールドを使用せず、互換性のために変更されていない状態を保持します。 |

### 2.6 タグ:0x60000800 {#26-atag0x60000800}

| アイテム | ATAG |
| --- | --- |
| タイプ | 六角形 |
| 値 | 32ビットDDRアドレス |
| 説明 | ATAG の DDR ストレージアドレス。 一部の新しいAPはDTSを使用し、このフィールドを使用しないでください。互換性のために削除または変更しないでください。 |

### 2.7 マシン:3226 {#27-machine3226}

| アイテム | MACHINE |
| --- | --- |
| タイプ | ストリング |
| タイトル | 255 (最高) |
| 説明 | カーネルの識別に使用されます。カーネルにマッチする必要があり、変更しないでください。 |

複数のプラットフォームのバリュー:

| チップ | MACHINE |
| --- | --- |
| RK29xx | 2929 |
| RK292X | 2928 |
| RK3066 | 3066 |
| RK3126C | 3126c |
| RK3326 | 3326 |
| RK3399 | 3399 |
| RK3308 | 3308 |

### 2.8 CHECK_MASK:0x80 {#28-check_mask0x80}

| アイテム | CHECK_MASK |
| --- | --- |
| タイプ | 六角形 |
| 値 | 0x80 (固定される) |
| 説明 | 変更は受け付けていません。 |

### 2.9 タイプ:GPT {#29-typegpt}

GPT パーティションテーブル識別子。 書き込みツールはCMDLINEのパーティションからGPTテーブルを作成します。 パラメータファイルはNVMストレージ(NAND、EMMCなど)に記述されません。

### 2.10 CMDLINE: {#210-cmdline}

console=ttyFIQ0 とroidboot.console=ttyFIQ0 はシリアルコンソールを定義します。 initrd=0x62000000,0x00800000では、最初の値はDDRと2番目のサイズでRAMDISKのロードアドレスです。 ソースは、RAMDISKのサイズが現在制限されていない状態です。 Androidの起動時にandroidboot.xxxの定義が使用され、一部のプラットフォームでカーネルDTSで定義されることがあります。 通常、これらの定義を変更することなく、リリースされたSDKのデフォルトを保持します。 MTDの仕切りの定義:

```text
mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

パーティション定義ノート:

1. 互換性のために、現在、すべてのAPは、 rk29xxnand を識別子として使用しています。

2. 0x00002000@0x00008000(boot) などのパーティションでは、@ の前の値は @ の開始位置であり、名前は括弧内にあります。 512バイトの全ての値が業界を占める。 このブートパーティションは、セクター0x8000で始まり、0x2000セクター(4MB)を占めます。

3. パフォーマンスのために、すべてのパーティションの開始は32KB(64セクター)に整列されなければなりません。そしてそのサイズは32KBの複数のものでなければなりません。

4. スペース形式の画像消去データをアップグレードします。 より優れた互換性のために、対応するパーティションを4MBに整列し、そのサイズを4MBの複数のものにします。

5. GPT では、パラメータアドレスは実際の論理ブロックアドレス(LBA)です。 例えば、EMMCとNANDの論理アドレス0x4000で0x4000にubootが書かれています。

| 名前 | パラメータアドレス | EMMC 論理アドレス | NAND 論理アドレス | サイズ |
| --- | --- | --- | --- | --- |
| GPT | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| 予約済み | -- | 0x2000 | 0x2000 | 4MB |
| UBOOT | 0x4000 | 0x4000 | 0x4000 | 4MB |
| TRUST | 0x6000 | 0x6000 | 0x6000 | 4MB |

最終的なパーティションの増殖を指定します。このツールは残りのスペースを割り当てます。

6. EMMC のレガシー cmdline パーティションでは、0–4MB は loader 用に予約されているため、すべてのパラメータのパーティションアドレスに 4MB を追加します。 例えば、0x2000で定義されるubootは、実際にGPTと同様に、0x4000でEMMCに書かれています。 NANDでは、すべてのアドレスは、古い製品との互換性のための実際の論理的アドレスです。0x2000で定義されたubootは、GPTとは異なり、NAND論理アドレス0x2000で書かれています。

| 名前 | パラメータアドレス | EMMC 論理アドレス | NAND 論理アドレス | サイズ |
| --- | --- | --- | --- | --- |
| 予約済み | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| パラメータ | -- | 0x2000 | 0x0 | 4MB |
| UBOOT | 0x2000 | 0x4000 | 0x2000 | 4MB |
| TRUST | 0x4000 | 0x6000 | 0x4000 | 4MB |

注:NAND FLASHシステムでは、パラメータと同じ4MB領域で、ローダーイメージを0x40で記述することができます。 有効なデータは、別のオフセットに保存され、重複しません。

## 3. . パーティション定義ルール {#3-partition-definition-rules}

1. bootrom、プリローダー、uboot、またはリカバリ前の信頼で書かれたすべてのパーティションを置きます。

2. プレローダー、uboot、または信頼によって書かれた顧客追加されたパーティションも回復を前払いしなければなりません。

3. Rockchip初期段階のファームウェアは、現在、誤った状態、vbmeta とセキュリティにアクセスします。回復する前に、すべてが必須です。

{% endraw %}
