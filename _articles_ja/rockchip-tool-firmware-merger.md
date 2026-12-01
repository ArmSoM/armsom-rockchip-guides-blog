---
title: Firmware_Merger:フラットRK、フラットGPT、コンパクトGPT画像
description: Firmware_Mergerはsetting.iniからイメージを作成します。 製造フローが定義された全ストレージレイアウトを必要とする場合に便利です。
excerpt: Firmware_Mergerはsetting.iniからイメージを作成します。 製造フローが定義された全ストレージレイアウトを必要とする場合に便利です。
translation_key: rockchip-tool-firmware-merger
slug: rockchip-tool-firmware-merger
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- Firmware_Merger
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Firmware_Merger](/assets/rockchip-tools/flows/firmware-merger-en.svg)

Firmware_Mergerは`setting.ini`からイメージを作成します。 製造フローが定義された全ストレージレイアウトを必要とする場合に便利です。 バンドルされたマニュアルの3つのフォーマットは、ライティングツールを選ぶ前に区別する必要があります。

## 出力形式を選択します。 {#choose-the-output-format}

| `Gpt_Enable` | ソースの意味 | ライティング・ルート |
|---|---|---|
| 空の値 | フラットRKファームウェア、RKミニローダー | マッチした生画像ワークフロー |
| `0` | フラットGPT、UブートSPL | マッチした生画像ワークフロー |
| `1` | コンパクトGPT | 必要な生産用具 |

空のマッピング/0/1 を正確に再現します。 `wl`の生の書き方をフラットイメージとして扱いません。 `Backup_Partition_Enable=1`はバックアップヘッダをリクエストします。フラッシュサイズが不明な場合など、空の値はドキュメントのデフォルトです。

## レイアウトを記述する {#describe-the-layout}

IDBlockは最初のパーティションでなければなりません。 ソース例は:

```text
Name=IDBlock
Type=0x2
PartOffset=0x40
PartSize=0x400
Flag=
File=Image/FlashData.bin,Image/FlashBoot.bin
```

マニュアルは、そのパーティションが2Mよりも小さくなければならない状態です。 ツールのフォーマットをチェックすることなく、16進数オフセットをバイトとして再解釈しないでください。 その後のパーティションでは、`Flag` はファイルを書き、そのパーティションを埋めます。 `0x2` はファイルなしで埋めます。 `0x1` はスキップします。 `0x4` は最後のパーティションが残りのスペースに成長させます。 `Type_Guid`は`[PARTITION_TYPE_GUID]`のキーを参照します。

## ビルドと検証 {#build-and-validate}

マッチした設定をコピーし、すべてのイメージパスを解決し、ストレージ容量に対するレイアウトを確認し、README のパッケージングコマンドを実行します。

```text
./firmware_merger -P setting.ini ./
```

これにより、ファイルを作成します。フラッシュは別のステップです。 想定サイズと生産サイズを比較し、ハッシュを録音し、適切なSDKツールでパーティションマッピングを検査します。 ハードウェアテストの前に、選択したライターが生成されたフォーマットをサポートしていることを確認します。

## よくある間違い {#common-mistakes}

欠損した画像パス、重複したパーティション、またはフラット出力でコンパクトを混同することは、別のUSBケーブルを試しては固定されません。 設定と入力イメージを単一のリリースユニットとして保持します。 バンドルされた例は、有効なArmSoMストレージレイアウトではなく、フォーマットリファレンスです。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/firmware-merger)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/ディレクトリスナップショット | `firmware-merger-linux-directory-snapshot.zip` | `798ce66df5ee1f22cd96f811bf9140e5e9f4f0f3977a4ef37acd54554d6992ea` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Firmware_Merger/Readme.txt;user_manual.txt;設定例

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [programmer_image_tool:eMMC、SPI NOR、NANDプログラマのupdate.imgを変換](/ja/articles/rockchip-tool-programmer-image-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
