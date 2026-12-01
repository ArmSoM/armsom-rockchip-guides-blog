---
title: upgrade_toolのダウンロード:コマンドラインRockchipファームウェアワークフロー
description: upgrade_toolは、反復可能なワークステーションの手順のためのRockusb操作を公開します。 このコレクションは、Linux 2.44、macOS 2.13、Windows 2.46を別々に提供しています。
excerpt: upgrade_toolは、反復可能なワークステーションの手順のためのRockusb操作を公開します。 このコレクションは、Linux 2.44、macOS 2.13、Windows 2.46を別々に提供しています。
translation_key: rockchip-tool-upgrade-tool
slug: rockchip-tool-upgrade-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- upgrade_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![upgrade_tool](/assets/rockchip-tools/flows/upgrade-tool-en.svg)

## コマンドラインマニュアル:バージョンとスコープ {#command-line-manual-versions-and-scope}

下の完全なワークフローは、中国語のV1.0マニュアルとV1.1をラベル付けしたファイルを組み合わせたものです。 後者はまだカバーに1.0を言うが、SPI NANDの消去を追加します。違いは明示的に保持されます。 ソースリスト RK3308, RK3326, RK3399, RK3328, RK3228H, RK3229, RK3368, RK3228, RK3288, RK3128, RK3126, RK3188, RK3036, RK1808, PX30, RV1109, RV1126, RK3566 とりあえず RK3568 . . . これはArmSoMのハードウェア検証リストではありません。

### 1. . アップグレードデバイスをリストする {#1-list-upgrade-devices}

```text
upgrade_tool ld
```

アップグレード可能なデバイスは、Rockusbと呼ばれる集合的に、LoaderまたはSmoscromモードにすることができます。 複数のボードを操作する前に、ターゲットを特定します。 LocationID は、永続番号ではありません。

### 2. . ブートをRAMにダウンロード {#2-download-boot-into-ram}

```text
upgrade_tool db rkxxloader.bin
```

マスロムでは、その後の通信の前にブートをダウンロードします。 デバイスストレージは記述しません。 故障時は、DDR/SoC または USB を適切にチェックし、再試行する前にデバイスを再起動します。 filename はソース例で、ボードにマッチした loader を使用します。

### 3. . ローダーをプログラムする {#3-program-the-loader}

```text
upgrade_tool ul rkxxloader.bin
upgrade_tool ul rkxxloader.bin -noreset
upgrade_tool ul rkxxloader.bin SPINOR
```

プログラミング後に再起動する3つのフォーム、再起動を抑制するか、複数のストレージタイプでデバイス上でSPINORを選択。 操作は、ブートをダウンロードし、IDBlockを生成し、ストレージを書き込みます。 また、フラッシュサポートとはんだ付けをチェックします。 断続的な通信障害のためにUSBを点検して下さい;繰り返す失敗のために装置を調査します。

### 4. . プログラムの仕切りのイメージ {#4-program-partition-images}

```text
upgrade_tool di -p parameter.txt
upgrade_tool di -k kernel.img
upgrade_tool di -u uboot.img -b boot.img
upgrade_tool di -vendor vendor.img
upgrade_tool di -boot_a boot.img -boot_b boot.img
```

パーティションテーブルを最初に書き、それから1つ以上の画像。 A/B パーティションを含む省略が存在しないとき、全パーティション名を使用します。 ソースの省略は続きます。 欠損/不用なファイル、サイズが大きい画像とUSBの故障を別々に診断します。アドレスを強制することは、パーティションサイズの誤差の修正ではありません。

| 選択オプション | 参加条件 |
|---|---|
| `-b` | `boot` |
| `-k` | `kernel` |
| `-r` | `recovery` |
| `-s` | `system` |
| `-u` | `uboot` |
| `-m` | `misc` |
| `-t` | `trust` |

### 5. .. スイッチローダーをマスロムに {#5-switch-loader-to-maskrom}

```text
upgrade_tool rd 3
```

### 6. .. アップグレード完全なファームウェア {#6-upgrade-complete-firmware}

```text
upgrade_tool uf update.img
upgrade_tool uf update.img -noreset
```

最初に起動せずに、マスクロームまたはローダーでアップグレード。 2番目のフォームは最終的な再起動を抑制します。 7つのソースの欠陥ケースは:欠落/ファイル; 無効なファームウェア識別子(チェックパッケージ)。 消化不良(チェック変更)); 読み込み障害(パックと再生を更新)。 そのパーティションよりも大きい画像; 間違ったチップフラグ(チップ情報と再梱包を読み取ります)。 そして通信障害(断続的なエラーのためのUSB、繰り返し可能なエラーのためのデバイス側)。

### 7. . アドレスで読み書き {#7-read-and-write-by-address}

```text
upgrade_tool wl 0x12000 oem.img
upgrade_tool rl 0x12000 0x2000 out.img
```

最初にLBA `0x12000`でファイルを書きます。 2つ目の読み込みは、`0x2000`で`0x12000`から`out.img`に始まります。 これらは、別のパーティションレイアウトで再利用するアドレスではなく、ソース例です。

### 8. . 消去とV1.1の違い {#8-erasure-and-the-v11-difference}

```text
upgrade_tool ef rkxxloader.bin
upgrade_tool el 0 0x2000
```

`ef`は、以前のブートダウンロードなしで、すべてのデータをマスクROMで消去します。 ソースリストeMMCとNAND。 `el` は、`0x2000` のセクター 0 から消去します。 V1.0 は eMMC だけをリストします。, V1.1 は `emmc|spinand|spinor` をリストします。. V1.1 は、この完全な SPI NAND 消去シーケンスを追加します。: マスロムを入力し、次の 2 行を順番に実行します。 `-1`は元の値です。使用前に対応する実装を確認してください。

```text
upgrade_tool db rkxxloader.bin
upgrade_tool el 0 -1
```

### 9. . デバイス情報を読む {#9-read-device-information}

```text
upgrade_tool rfi
upgrade_tool rci
upgrade_tool pl
```

それぞれ記憶情報、破片IDおよび仕切りのテーブルを読んで下さい。

### 日 時 ストレージの選択 {#10-select-storage}

```text
upgrade_tool ssd
```

正常にダウンロードした後、実行します。 ブート マスクロームで. `*`は現在のストレージをマークします。 希望するストレージの前に示されている番号を入力してください。

### 11.11.11 デバイスを選択 {#11-select-a-device}

```text
upgrade_tool -s 100 ul rkxxloader.bin
```

対象の LocationID を取得し、`-s` で選択するために `ld` を使用してください。 `100` は例です。 このデバイス選択 `-s` には、`di -s` のシステムパーティションの省略から異なるスコープがあります。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/upgrade-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/ 2.44 の | `upgrade_tool_v2.44_for_linux.zip` | `b779239cb1dc6cadd823520439e4163cf223145d048e6b5f9eaf1735b407cff8` |
| macOS / 2.13 | `upgrade_tool_v2.13_for_mac.zip` | `d49db00e892b72a1760b9766b5e4ab998e75a17a37cb3acc8bf13b981b0ffc34` |
| ウィンドウズ/ 2.46 | `upgrade_tool_v2.46.zip` | `de1dc7ce00ed5cfdaa0432f1c7e3efaf096e5dbb7e0ad851345739f6342c06dc` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- 命令行开发工具使用文档 .pdfの
- 命令行开发工具使用文档v1.1.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ](/ja/articles/099-rockchip-storage-application/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
