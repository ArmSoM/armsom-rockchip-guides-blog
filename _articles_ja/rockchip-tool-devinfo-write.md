---
title: RKDevInfoWriteTool:制御シリアル番号とMACのプロビジョニング
description: RKDevInfoWriteToolはSN、Wi-Fi、LAN、Bluetoothなどのデバイス情報フィールドを公開しています。
excerpt: RKDevInfoWriteToolはSN、Wi-Fi、LAN、Bluetoothなどのデバイス情報フィールドを公開しています。
translation_key: rockchip-tool-devinfo-write
slug: rockchip-tool-devinfo-write
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- RKDevInfoWriteToolの特長
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![RKDevInfoWriteToolの特長](/assets/rockchip-tools/flows/devinfo-write-en.svg)

RKDevInfoWriteToolはSN、Wi-Fi、LAN、Bluetoothなどのデバイス情報フィールドを公開しています。 インターフェイスにはセキュリティ関連項目も含まれています。フィールドを見ると、その項目がボードがサポートしていることを証明しません。 アイデンティティの割り当ておよびセキュリティのプロビジョニングを別々の製造機能として扱います。

## クリーンパッケージを使用する {#use-the-clean-package}

ArmSoMのリパックは、歴史的なログ、保存された構成、`DEVNAME.bin`を削除し、実行可能ファイルは変更されません。 新鮮なステーション構成を作成します。 パッケージの言語リソースは、読み取り、書き込み、シングル、ローダー、テスト、再起動制御を表示しますが、完全なPDFが見つかりませんでした。そのため、デバイス側のストレージ動作が一致するSDKから来なければなりません。

## 割り当てのledgerを確立して下さい {#establish-an-allocation-ledger}

書き込む前に、シリアル番号とネットワークアドレスを割り当てる、許可された範囲と重複チェックを定義します。 製品のMACアドレスの割り当てのみを使用してください。 顧客識別子と割り当てファイルをプライベートに保ちます。 製造バッチ全体で例の値を再使用しないでください。

## 1つのデバイスを検証 {#validate-one-device}

ボードの身元確認とファームウェアの確認、BSPがサポートするフィールドのみの検査を行います。 意図したソース/範囲を設定し、必要な書き込みフィールドのみを有効にします。 自動化前に制御された単一デバイス試験を使用してください。 実行中のOSまたはボードAPIを通じて、サポートされている ID を検証し、永続性を再起動して検証する場所を読んでください。

## ハンドルの失敗は意図的に分解します {#handle-failures-deliberately}

消費されたID、デバイスの状態、および読み戻りを記録します。 タイムアウト後、置換を割り当てる前に、値が実際に書かれていたかどうかを再確認します。 `ForceWrite`、消去、RPMBおよびロック関連の制御は通常のSNの失敗のためのデフォルト修正ではないです。 それらの使用は、対応するボード/セキュリティ手順が必要です。 顧客識別子やライセンスキーは、このダウンロードに含まれています。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/devinfo-write)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/ 1.3.7 | `RKDevInfoWriteTool-v1.3.7-clean.zip` | `66a3a94142470356adc8c7e3a2b9ba2deee60fd3bb7bcbba9c196c2534eb6f3a` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- RKDevInfoWriteTool-v1.3.7.zip: English.ini、設定UIリソースとパッケージ在庫

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [HDCPキーライター:パッケージ認証キーと制御デバイスプロビジョニング](/ja/articles/rockchip-tool-hdcp-key-writer/)
- [RKPCBATool 1.2.1:Linuxボードの機能テストとオペレータチェックの設定](/ja/articles/rockchip-tool-pcba-tool/)
- [EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意](/ja/articles/rockchip-tool-efuse-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
