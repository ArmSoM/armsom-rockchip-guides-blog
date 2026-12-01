---
title: RKPCBATool 1.2.1:Linuxボードの機能テストとオペレータチェックの設定
description: RKPCBAToolは、WindowsホストアプリケーションとLinuxターゲットのテストプログラムを組み合わせます。
excerpt: RKPCBAToolは、WindowsホストアプリケーションとLinuxターゲットのテストプログラムを組み合わせます。
translation_key: rockchip-tool-pcba-tool
slug: rockchip-tool-pcba-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- RKPCBAToolの特長
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![RKPCBAToolの特長](/assets/rockchip-tools/flows/pcba-tool-en.svg)

## PCBAのマニュアルは4つの言語の記事として利用できます {#the-pcba-manual-is-available-as-four-language-articles}

パッケージには、37ページ中国語と43ページの英語RK-KF-YF-301 V1.2.0マニュアルが含まれており、既存のLinux PCBA Developer Guideの主要ソースに一致しています。 同じ80ページを複製する代わりに、完全な編集可能な技術の記事を再使用します。 下記リンクは、PDFダウンロードではなく、記事のテキストを開きます。

完全なガイドは、インストール/ADBパス、JSONテスト項目、自動/手動判断、再起動設定、二次開発およびパッケージ、ソフトウェアアーキテクチャ、すべての9つのプロトコルテーブル、デバイス側のコードとrootfs /回復ビルド、ディスプレイ装備PCBAテスト、インストール、ADB転送、Windows 10、アップロードファイル - 失敗トラブルシューティング。

[Linux PCBA 開発者ガイドをフル読み込む](/ja/articles/197-rockchip-linux-pcba/)

- 1. . PCBAテストツール
- 2. . PCBAソフトウェア設計ガイド
- 3. . PCBAのテストのためのコードフレームワーク
- 4. . PCBAテストとスクリーン
- 5. .. エクステンション

### パッケージとマニュアルバージョンを分離 {#separate-package-and-manual-versions}

パッケージV1.2.1、手動V1.2.0およびプロダクトテーブルV1.7は別の版の識別子です。 中国語は、古いカメラボタンセクションを削除し、英語が保持します。 完全なガイドは、歴史をラベル付けし、新しい自動カメラテストを分離します。 RK3358、プロトコルTPYE/TYPE、CMD/RES、コードパスの違いは、無声で修正された推測ではなく、追跡可能なソースの矛盾を維持します。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/pcba-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Windows のホスト + Linux のターゲット/1.2.1 | `RKPCBATool_v1.2.1_20251226.zip` | `ec3747fa2360e8e1793920882d7ec51a4aa1087a4cfab5d3c218f677999440bc` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Rockchip_Developer_Guide_Linux_PCBA_CN.pdf
- Rockchip_Developer_Guide_Linux_PCBA_EN.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipLinux PCBAテスト開発者ガイド](/ja/articles/197-rockchip-linux-pcba/)
- [RockchipPCBAテストツール開発者ガイド](/ja/articles/252-rockchip-pcba-test-tool/)
- [RKDevInfoWriteTool:管理されたシリアル番号とMACのプロビジョニング](/ja/articles/rockchip-tool-devinfo-write/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
