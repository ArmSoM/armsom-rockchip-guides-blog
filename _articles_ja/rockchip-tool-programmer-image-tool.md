---
title: programmer_image_tool:eMMC、SPI NORおよびNANDのプログラマーのためのupdate.imgを転換して下さい
description: programmer_image_toolは、製造プログラマー向けのデータにパッケージ化されたファームウェアをオンにします。 ホストにファイルを用意します。接続されたボードを直接フラッシュしません。
excerpt: programmer_image_toolは、製造プログラマー向けのデータにパッケージ化されたファームウェアをオンにします。 ホストにファイルを用意します。接続されたボードを直接フラッシュしません。
translation_key: rockchip-tool-programmer-image-tool
slug: rockchip-tool-programmer-image-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- programmer_image_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![programmer_image_tool](/assets/rockchip-tools/flows/programmer-image-tool-en.svg)

## programmer_image_tool: マニュアルからのすべての例 {#programmer_image_tool-all-examples-from-both-manuals}

2つの`user_manual.pdf`ファイルはLinux 1.26とWindows 1.28に同梱され、4つのコマンドが同じです。 Linux の使用法記述セクションに壊れたローカル イメージの参照があります; Windows マニュアルはあらゆるテキスト例と共に下の助けのスクリーンショットを、再現しました。 出力はプログラマーイメージです。生成はボードをフラッシュしません。

### 1. eMMC {#1-emmc}

```text
./programmer_image_tool -i update.img -t emmc
```

プログラムディレクトリに `out_image.bin` を生成します。

### 2. . SPI NOR(スピ ノース) {#2-spi-nor}

```text
./programmer_image_tool -i update.img -t spinor
```

また、プログラムディレクトリに`out_image.bin`を生成しますが、SPI NORの場合、eMMC出力では変更できません。

### 3. . SPI NAND: 256 KBブロック、4 KBページ {#3-spi-nand-256-kb-block-4-kb-page}

```text
./programmer_image_tool -i update.img -b 256 -p 4 -t spinand -o out
```

`out` にパーティション名画像が生成されます。 ソースはプレースホルダー`partiiton_name.img`を綴ります。これは、操作されたスペルミスではなく、パーティション名を記述します。

### 4. . SLC NAND: 256 KBブロック、4 KBページ、256 B OOB {#4-slc-nand-256-kb-block-4-kb-page-256-b-oob}

```text
./programmer_image_tool -i update.img -b 256 -p 4 -s 256 -t slc -2 -o rockdev
```

`rockdev` のパーティションイメージを生成します。 ソースの見出しは、コマンドが`-p 4`と`-2`を使用する間、さらには`2k_page`を言います。 両方保存されます。下のヘルプスクリーンショットは、ページごとの2kデータとして`-2`を確認しています。物理的なページサイズの変更はありません。 実際のNANDデータシートとツールのヘルプを確認してください。

## ヘルプスクリーンショットからの完全なオプション {#complete-options-from-the-help-screenshot}

Windows のソーススクリーンショットは、`-2` が 1 つのページで 2k のデータを意味し、`-p 4` を 2 KB の物理的なページに変更しないことを確認します。 コピー可能な転写は以下のとおりです。 SYNOPSIS は、OPTIONS よりも少ないオプションをリストします。そのソースの差が保持されます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/454e7646c90d/p01-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/454e7646c90d/p01-f01.webp" alt="programmer_image_toolコマンドヘルプ" width="894" height="422" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1:programmer_image_toolコマンドヘルプ</strong></figcaption>
</figure>

```text
NAME
    programmer_image_tool - creating image for programming on flash
SYNOPSIS
    programmer_image_tool [-iotbpsvh]
DESCRIPTION
    This tool aims to convert firmware into image for programming
    From now on,it can support slc nand(rk)|spi nand|nor|emmc.
OPTIONS:
    -i    input file
    -o    output directory
    -t    storage type,range in[SLC|SPINAND|SPINOR|EMMC]
    -f    input format,range in[UPDATE|PARAMETER|IMAGE]
    -b    block size,unit KB
    -p    page size,unit KB
    -s    oob size,unit B
    -2    2k data in one page
    -1    single idblock
    -d    set idblock start sector
    -l    using page linked list
    -v    show version
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/47ce51e919d3/p01-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/47ce51e919d3/p01-f01.webp" alt="入力形式とidblockオプション" width="1026" height="526" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2:入力形式とidblockオプション</strong></figcaption>
</figure>

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/programmer-image-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.22 の | `programmer_image_tool_v1.26_linux.tar.gz` | `ea38df34e97cd697aa53d09af06fa1ff2b0847fe2c9699c49d1890509cc5c0d0` |
| ウィンドウズ/ 1.28 | `programmer_image_tool_v1.28.zip` | `696d07d8232a637ef59b724d0c0522e500fc9f26571c2633d96271ffce48e56f` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- user_manual.pdf
- user_manual.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Firmware_Merger:フラットRK、フラットGPT、コンパクトGPT画像](/ja/articles/rockchip-tool-firmware-merger/)
- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ](/ja/articles/099-rockchip-storage-application/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
