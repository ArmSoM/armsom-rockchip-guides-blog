---
title: Rockchipパラメータファイル形式1.4:フィールド、GPTおよびレガシーの仕切り
description: Rockchipパラメータファイル形式1.4:フィールド、GPTおよびレガシーの仕切り
excerpt: Rockchipパラメータファイル形式1.4:フィールド、GPTおよびレガシーの仕切り
translation_key: 238-rockchip-parameter-file-format
slug: 238-rockchip-parameter-file-format
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- パラメータ
- GPT
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipパラメータファイル形式1.4:フィールド、GPTおよびレガシーの仕切り

ArmSoMプラットフォームリファレンス、唯一の中国ソースRockchipパラメータファイルフォーマット1.4(2018.1、5ページ)に基づいて。 中国語、ロシア語、ドイツ語の翻訳は英語のソースが提供されず、すべての4つの言語は2つの技術的な数字を使用します。 ハードウェア検証は行わず、リストされていない SoCs や ArmSoM ボードとの互換性は主張されていません。 実際のSDK、ブートチェーン、ストレージ、ボードのパーティションレイアウトを確認します。 フラッシュや再パーティションは、データを破壊することができます: バックアップ第一に.

内部ソースの違い:セクション3.6はATAG `0x60000800`を与えます。スクリーンショットは`0x00200800`を示しています。 セクション3.7は、スクリーンショットとRK3326識別子リストが`3326`と言う間、マシン`3226`を見出しています。 どちらも検証済みでなければ、明示的に保持されます。 `updata.img`は、ソースのスペルを保持し、実際のSDKパッケージ名を確認してください。 MB/KB表記は保持されます;仕切りの算術の使用512バイト/セクター。 GPTスクリーンショットは、後述の例と異なるため、混在しない。 スクリーンショット`androidboot.selinux=permissive`は、生産セキュリティのアドバイスではなく、歴史的な例です。

## 1. . プロフィール {#1-overview}

Rockchip Androidプラットフォームは、ファームウェアバージョンやストレージパーティションなどのシステムパラメータを設定するためにパラメーターファイルを使用します。 それぞれのフィールドを理解した上でのみ、この重要な構成を変更する必要があります。無効な設定は、システムが動作しなくなる可能性があります。 ファイルは 64KB を超過してはならない。

ソースリスト RK3066、RK3168、RK3188、RK3288、RK312X、RK3036、RK3399、RK3368、RK322X、RK3328およびRK3326、他の間で。

## 2. . パラメータファイル例 {#2-parameter-file-examples}

元の図は、GPTとレガシーのcmdlineの分割を示しています。 ファイルはプロジェクトとプラットフォーム間で異なります。このガイドでは、RK3326リファレンス定義を使用してフィールドについて説明します。 スクリーンショットコードも下書きし、C++LINEテキストを論理行に結合します。

![図1:GPTの分割](/docs/rockchip-parameter-file-format/assets/cn-p002-figure-01.webp)

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER:rk3326
MAGIC:0x5041524B
ATAG:0x00200800
MACHINE:3326
CHECK_MASK:0x80
TYPE:GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00008000@0x0000a000(resource),0x00010000@0x00012000(kernel),0x00010000@0x00022000(boot),0x00020000@0x00032000(recovery),0x00038000@0x00052000(backup),0x00002000@0x0008a000(security),0x00100000@0x0008c000(cache),0x00400000@0x0018c000(system),0x00008000@0x0058c000(metadata),0x00080000@0x00594000(vendor),0x00080000@0x00614000(oem),0x00000400@0x00694000(frp),-@0x00694400(userdata:grow)
```

![図2: 従来のcmdlineの分割](/docs/rockchip-parameter-file-format/assets/cn-p002-figure-02.webp)

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER:rk3326
MAGIC:0x5041524B
ATAG:0x00200800
MACHINE:3326
CHECK_MASK:0x80
CMDLINE:console=ttyFIQ0 androidboot.baseband=N/A androidboot.selinux=permissive androidboot.veritymode=/dev/block/rknand_metadata androidboot.hardware=rk30board androidboot.console=ttyFIQ0 init=/init initrd=0x62000000,0x00800000 mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

## 3. . フィールドの説明 {#3-field-descriptions}

### 3.1. `FIRMWARE_VER:8.1` {#31-firmware_ver81}

ファームウェアバージョンは、ソースの`updata.img`と呼ばれる画像を梱包する際に使用します。アップグレードツールはファームウェアのバージョンを特定するために使用します。

### 3.2. `MACHINE_MODEL:RK3326` {#32-machine_modelrk3326}

`updata.img`を詰めるとき使用される機械モデル。 アップグレードツールで表示するためにプロジェクトをカスタマイズできます。 回復アップデートはファームウェアの互換性をチェックするために使用できます。

### 3.3. `MACHINE_ID:007` {#33-machine_id007}

`updata.img`を詰めるとき使用される手紙および数字を結合するかもしれないプロダクト開発ID。 異なるプロジェクトでは、異なるIDを使用してモデルを識別します。回復の更新は、ファームウェアの互換性をチェックするためにそれを使うこともできます。

### 3.4. `MANUFACTURER: rk3326` {#34-manufacturer-rk3326}

`updata.img`を詰めるとき使用される製造業者情報;改善用具の表示のためにカスタマイズ可能。

### 3.5. `MAGIC: 0x5041524B` {#35-magic-0x5041524b}

MAGIC 値: 変更しないでください。 一部の新しいAPはDTSを使用し、このフィールドを使用しないでくださいが、互換性のために削除または変更されなければなりません。

### 3.6. `ATAG: 0x60000800` {#36-atag-0x60000800}

ATAG を変更しないでください。 一部のAPはDTSを使用し、このフィールドを使用せず、互換性のために変更されていないままである必要があります。

### 3.7. `MACHINE: 3226` {#37-machine-3226}

カーネルの識別に使用されます。カーネルと一致し、任意に変更されなければなりません。 ソースコードの識別コードは続きます。

```text
RK29xx: MACHINE:2929
RK292x: MACHINE:2928
RK3066: MACHINE:3066
RK3326: MACHINE:3326
```

### 3.8. `CHECK_MASK: 0x80` {#38-check_mask-0x80}

所定のフィールドは変更しません。

### 3.9. `TYPE: GPT` {#39-type-gpt}

CMDLINEパーティション定義がGPTを作成するために使用されることを指定します。 パラメータファイル自体がNANDやEMMCなどのNVMデバイスにフラッシュされていない、このモードでは、ソースの状態。

### 3.10. . コンテンツ {#310-cmdline}

`console=ttyFIQ0 androidboot.console=ttyFIQ0`はシリアルコンソールを定義します。

`initrd=0x62000000,0x00800000` では、最初の値は boot.img の SDRAM の読み込みアドレスであり、2 つは ramdisk サイズです。 ラムディスクサイズが制限されていない状態をその時に状態にします。

Android 起動時に `androidboot.xxx` が使用されます。一部のプラットフォームでは、カーネル DTS で定義します。 通常は、リリースされたSDKのデフォルトを保持します。

#### MTDパーティション定義 {#mtd-partition-definitions}

```text
mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),0x00002000@0x00006000(misc),0x00008000@0x00008000(resource),0x00010000@0x00010000(kernel),0x00010000@0x00020000(boot),0x00020000@0x00030000(recovery),0x00038000@0x00050000(backup),0x00002000@0x00088000(security),0x00100000@0x0008a000(cache),0x00400000@0x0018a000(system),0x00008000@0x0058a000(metadata),0x00080000@0x00592000(vendor),0x00080000@0x00612000(oem),0x00000400@0x00692000(frp),-@0x00692400(userdata)
```

1. 互換性のために、ソースが説明するRK APは、`rk29xxnand`識別子を使用します。

2. `0x00002000@0x00008000(boot)`では、`@`の前の値はパーティションサイズで、開始後の値と括弧は名前を含んでいます。 値はセクターです。 1 部門 = 512 バイト。 このブートは0x8000セクターで始まり、0x2000セクターにスパンします。4MB ソース(4つのバイナリ単位のMiB)。

3. 性能のために、パーティションは32KB(64のセクター)に整列し、サイズは32KBの複数のものでなければなりません。

4. スペーサーのフォーマット画像の更新はデータを消去します。 より優れた互換性のために、対応するパーティションを4MBに揃え、4MBの複数のサイズを使用する。

5. GPTモードでは、パラメータアドレスは実際の論理ブロックアドレス(LBA)です。 uboot が 0x4000 で定義されている場合は、EMMC と NAND の両方で 論理アドレス 0x4000 でフラッシュされます。 最終的なパーティションは、ツールが残りのスペースを割り当てるように成長を指定しなければなりません。

| 名前 | パラメータアドレス | EMMC 論理アドレス | NAND 論理アドレス | サイズ |
| --- | --- | --- | --- | --- |
| GPT | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| 予約済み | -- | 0x2000 | 0x2000 | 4MB |
| UBOOT | 0x4000 | 0x4000 | 0x4000 | 4MB |
| TRUST | 0x6000 | 0x6000 | 0x6000 | 4MB |

6. レガシーcmdlineモードは、EMMCの最初の0-4MBをローダー用にリザーブします。そのため、4MB(0x2000セクター)をパラメータアドレスに追加します。 0x2000でのuboot定義は、EMMCアドレス0x4000で書かれており、GPT例にマッチしています。 旧製品との互換性のために、NANDは定義されたアドレスを直接使用します。0x2000はGPTの例とは異なり、0x2000で書かれています。

| 名前 | パラメータアドレス | EMMC 論理アドレス | NAND 論理アドレス | サイズ |
| --- | --- | --- | --- | --- |
| 予約済み | -- | 0 | 0 | 32KB |
| LOADER | -- | 0x40 | 0x40 | 4MB-32KB |
| パラメータ | -- | 0x2000 | 0x0 | 4MB |
| UBOOT | 0x2000 | 0x4000 | 0x2000 | 4MB |
| TRUST | 0x4000 | 0x6000 | 0x4000 | 4MB |

NAND FLASH デバイスは、同じ 4MB 領域内で、0x40 で loader をパラメーターとして記述できます。 有効なデータが重複することなく、別の位置を占有するソースの状態。 これは任意のカスタムレイアウトを安全にしません。

## 4. . 一般的な問題とソリューション {#4-common-problems-and-solutions}

ページ 5 には、質問や回答がなくても、この見出しのみが含まれています。 コンテンツが未然に発明されていないこと

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
