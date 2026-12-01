---
title: 'ParameterTool 1.2: フラッシュする前にRockchipパーティションパラメータを見直します'
description: パーティションパラメータは、ファイルが保存時に書かれている場所に画像パッケージを接続します。 ParameterToolは、parameter_tool.exeとして設定とネストされたboot_mergerアーカイブを付属しています。
excerpt: パーティションパラメータは、ファイルが保存時に書かれている場所に画像パッケージを接続します。 ParameterToolは、parameter_tool.exeとして設定とネストされたboot_mergerアーカイブを付属しています。
translation_key: rockchip-tool-parameter-tool
slug: rockchip-tool-parameter-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- パラメータツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![パラメータツール](/assets/rockchip-tools/flows/parameter-tool-en.svg)

パーティションパラメータは、ファイルが保存時に書かれている場所に画像パッケージを接続します。 パラメータツールは、`parameter_tool.exe`として設定とネストされたboot_mergerアーカイブが供給されます。 このパッケージにはスタンドアローンのユーザーPDFはありません。そのため、以下のワークフローは、ドキュメントされていないUIボタンではなく、検証可能なパラメータレビューに焦点を当てています。

## ボードの作業レイアウトから始めましょう {#start-from-the-boards-working-layout}

実際のSDKパラメータファイルをコピーして、元のSDKパラメータを保持します。 記録記憶容量、仕切りの順序、名前、オフセット、サイズおよびあらゆる成長に終えられた仕切り。 そのSDKのフォーマットで使われる単位を、16進数値に変換する前に確認します。 六角に書かれている数字はバイトアドレスが自動的にありません。

## ひとつのコヒーレントチェンジを {#make-one-coherent-change}

各拡大画像では、最終生成サイズを予約したパーティションと、フォーマットメタデータを含む比較します。 パーティションの開始と総デバイスの容量を確認します。 `package-file`、RKDevToolダウンロード行とそれらを参照する任意のブート引数で同期されたパーティション名を保持してください。 A/B 製品は、一貫したスロット名と起動/更新ロジックを必要とします。これは単なるエントリを複製するものではありません。

## 保存したファイルを有効にします {#validate-the-saved-file}

編集したファイルテキストを元のファイルと比較し、意図しない変更を調べ、一致するSDKを使用してファームウェアを再生成および解凍します。 結果パラメータを再インポートする RKDevTool 生成されたダウンロード行をすぐに実行せずに検査します。 バックアップと回復ルートで開発デバイス上の最終的なレイアウトをテストします。

## 包装の洞窟 {#packaging-caveats}

ネストされたboot_merger ZIPは、追加のユニークなツールやマニュアルではなく、そのツールの別のコピーです。 ソースパッケージに保存しますが、古いローダーフォーマットは新しいSoCにマッチすると仮定しません。 このアーカイブは、ユニバーサルArmSoMパーティションテーブルを公開するための基礎を単独で提供します。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/parameter-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/1.2 | `ParameterTool_v1.2.zip` | `46e4cda5ca71bd12444fc75c517753fe0f3fda9db1ce3917d1a5a3f48e92a6f2` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- ParameterTool_v1.2.zip: parameter_tool.exe、config.json、ネストboot_merger_v1.32_win.zip; 既存のストレージガイド

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ](/ja/articles/099-rockchip-storage-application/)
- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
