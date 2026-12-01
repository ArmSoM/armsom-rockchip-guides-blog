---
title: 'Linux SecurityDM: dm のverity および暗号化されたrootfs の点検'
description: Linux SecurityDM 1.01 には、mkdm.sh パイプライン、設定、ブートイメージツール、ネストされた ramdisk アーカイブが含まれている。 モードには、dmv、fde、fde-s、ramdisk が含まれます。
excerpt: Linux SecurityDM 1.01 には、mkdm.sh パイプライン、設定、ブートイメージツール、ネストされた ramdisk アーカイブが含まれている。 モードには、dmv、fde、fde-s、ramdisk が含まれます。
translation_key: rockchip-tool-linux-dm
slug: rockchip-tool-linux-dm
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- Linux のセキュリティ DM
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux のセキュリティ DM](/assets/rockchip-tools/flows/linux-dm-en.svg)

Linux SecurityDM 1.01 には、`mkdm.sh` パイプライン、設定、ブートイメージツール、ネストされた ramdisk アーカイブが含まれている。 モードは`dmv`、`fde`、`fde-s`および`ramdisk`を含んでいます。 これらは、異なる完全性/暗号化と画像準備タスクを提供します。

## 実行前の視点 {#inspect-before-execution}

スクリプト、ラムディスクのコンテンツ、および実際の画像を提供する前にヘルプをお読みください。

```text
./mkdm.sh --help
```

スクリプトは、`-d` を root パーティション、`-s` を読み取り専用システムイメージ、`-k` カーネル、`-r` リソース、`-c` 設定、`-m` モードをサポートしています。 長いオプションには、入力/出力パス、ファイルシステムタイプ、画像サイズが含まれます。 マッチングBSPから値を選択します。別の製品からコピーされたパーティションパスは、誤ったデバイスをターゲットにすることができます。

## 独立したイメージワークフローの構築 {#build-an-isolated-image-workflow}

元のファイルシステム、カーネル、リソースイメージのコピーをキープします。 rootファイルシステムが読み取り専用であるか、完全性チェックや暗号化が必要かどうかを判断します。 スクリプトの`dmv`パスは、読み取り専用のファイルシステムが期待されます。暗号化された画像パスは、圧縮されたファイルシステム入力と互換性を想定してはいけません。

実装は、特権マウント、ループデバイス、`dmsetup` を使用できます。 管理されたビルドホストでのみ、レビューされたビルド手順を実行します。 パッシブなドキュメントビューアとしてこれを扱うことはありません。 スクリプトはキーパラメータを印刷できるため、テスト値と赤字ログは生成の統合前に不可欠です。

## 起動依存性を検証 {#validate-the-boot-dependency}

カーネルの設定、 ramdisk/init ロジック、 パラメータのマッピングと生成されたファイルシステムが同意しなければなりません。 ノーマルブート、破損したデータ処理、復元、非生産材料のアップデートを最初にテストします。 生成されたブートイメージは、ボード上でストレージや暗号化が有効になっているという証拠ではありません。 完全なビルド入力と再現性のためのハッシュを保存します。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/linux-dm)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.01 の | `Linux_SecurityDM_v1_01.tar.gz` | `2db8bc9618a326f624e5bc519f95ac00ec33df6db47ba82ab446367fa4de5912` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Linux_SecurityDM_v1_01.tar.gz:mkdm.sh、構成およびネストされたramdiskのアーカイブ

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Linux SecurityAVB: キー、署名されたブート画像とバージョンの境界](/ja/articles/rockchip-tool-linux-avb/)
- [RockchipLinuxセキュアブート開発者ガイド](/ja/articles/203-rockchip-linux-secure-boot/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
