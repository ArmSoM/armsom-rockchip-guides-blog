---
title: BoardProofTool 1.01:ダウンロード、CPU IDの処理と統合チェックリスト
description: BoardProofToolは、Windowsパッケージとして提供され、FreshDll、RKUpgrade_DLL.dllとQtの依存性。 修正ノートは、最後のCPU IDバイトをドロップする明示的に修正します。
excerpt: BoardProofToolは、Windowsパッケージとして提供され、FreshDll、RKUpgrade_DLL.dllとQtの依存性。 修正ノートは、最後のCPU IDバイトをドロップする明示的に修正します。
translation_key: rockchip-tool-board-proof
slug: rockchip-tool-board-proof
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- ボードプロフツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![ボードプロフツール](/assets/rockchip-tools/flows/board-proof-en.svg)

BoardProofToolは、`ProofDll.dll`、`RKUpgrade_DLL.dll`およびQtの依存関係を持つWindowsパッケージとして提供されます。 修正ノートは、最後のCPU IDバイトをドロップする明示的に修正します。 デバイス ID を使用する際の詳細は重要ですが、付属のファイルは保護アルゴリズムやプロビジョニングプロトコルを定義する完全な PDF を含んでいません。

## パッケージの不正確な状態を保って下さい {#keep-the-package-intact}

`platforms/qwindows.dll`を含むすべてのファイルを抽出します。実行可能だけをコピーすると、Qtプラットフォームプラグインエラーが発生する可能性があります。 `config.json`は`DLL=ProofDll.dll`を仕様し、ログを有効にします。 `APP_VERSION`は、アーカイブ/リビジョンが1.01である間、`v1.0`を維持します。 両方の事実を上流の設定を書き換えるのではなく、静かに保ちます。

## アイデンティティの参照を確立して下さい {#establish-an-identity-reference}

書き込み指向の統合の前に、ボードSDKの文書化された読み取り手順を使用してデバイス識別子を取得します。 先頭のゼロと最後のバイトを含む、全バイトの長さと表現を録音します。 ツールの結果を指定したサンプルに比較します。 トランジケートされたCPU IDは、それ以外の可燃性レコードを無効化することができます。IDはシリアル番号または秘密鍵を自動的に無効にすることはできません。

## 不足している統合契約を定義する {#define-the-missing-integration-contract}

実際の展開では、入力、出力形式、サポートされる SoCs、ターゲット通信モード、成功の意味のマッチング BSP ガイダンスを取得します。 動作がホストファイルやデバイスの状態を導き出すかどうかを決定します。 これらのポイントはファイル名や2行のリビジョンノートによって確立されていないため、このガイドはランボタンワークフローを発明しません。

## 受諾書の記録 {#acceptance-record}

パッケージハッシュ、DLLバージョン、ボードリビジョン、SDK、フル識別子の比較、および期待される出力をキープします。 デバイス識別子を含む場合は、ログを個人的に保存します。 この記事では、検証済みのパッケージの事実と準備手順を提供します。 ボード固有の書き込み手順は、供給され検証されるままです。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/board-proof)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/ 1.01 | `BoardProofTool_v1.01_20240823_02.zip` | `72c732d7c91ba7742c4c36d2a549171f9289d820c3d50aad468e38cdd7806029` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- BoardProofTool_v1.01_20240823_02.zip: config.json、revision.logおよび実行可能/依存性の在庫

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RKDevInfoWriteTool:管理されたシリアル番号とMACのプロビジョニング](/ja/articles/rockchip-tool-devinfo-write/)
- [EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意](/ja/articles/rockchip-tool-efuse-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
